# Alpha Smart Home: Night Guard with Evidence (阿爾法智慧宅：夜幕守護)

Final project, Microprocessor Systems Lab (微算機系統實習), Group 20.
Board: Jetson TX2, L4T R32.5.1, kernel 4.9.201-tegra, CUDA 10.2, TensorRT 7.1.3, OpenCV 4.1.1, Qt 5.

## 1. The idea in one paragraph

At dusk, the light sensor (LDR + MCP3008) switches the house into guard mode and starts the camera. When the PIR sensor detects motion, YOLOv8n-pose (the TensorRT engine from Lab 9) looks for a person and checks the colour at their wrists. A **blue band** means the owner, so nothing happens. **No band** means an intruder: the red LED blinks, a photo is saved and sent to the phone, and the phone answers **"It's me" (是我本人)** or **"Alarm" (觸發警報)**. Opening the vault takes two people: the password is typed in the Qt console, a family member presses **Authorize** on the phone, the camera confirms the blue band, and only then does the console call `ioctl(VAULT_IOC_UNLOCK)`. The driver checks the password itself, and every attempt and event is written to a black box in kernel memory that the console shows in its System Log tab.

## 2. What is in `Final_第20組_Code.zip`

| Folder / file | Contents |
|---|---|
| `vault_driver/` | The `/dev/vault` driver: `ioctl` calls to check the password, lock, record events and read the status; a 128-entry circular black box (time, type, password, result) read with `read()`; the PIR sensor built into the driver with its GPIO interrupt |
| `app/` | The Qt console with 5 worker threads and mutexes: camera and YOLO from Lab 9, blue-band detection at the wrists, steady and blinking LEDs, polling of the server and upload of the intruder photo, and the System Log tab |
| `server/server.py` | The phone page with Authorize, the intruder photo and the 是我 / 警報 buttons. Standard library only, so it runs on the VM's Python 3.6 |
| `adc_driver/`, `button_driver/` | The MCP3008 (`/dev/spi_demo`) and button (`/dev/button`) drivers from Labs 8 and 9 |
| `scripts/` | Install Qt, share the VM's internet, load the drivers, test the LEDs and the PIR, run the app, start the server and the tunnel |
| `FINAL_GUIDE.md` | Day-by-day steps, a 4-minute demo script and a troubleshooting table (in Spanish) |
| `README.md` | Requirement-to-file map |

## 3. How it covers the six requirements

| Requirement | How |
|---|---|
| 1. GUI (10%) | Qt window: 4 scene keys (回家模式, 劇院模式, 離家警戒, 保險室解鎖), password field, digital-output panel (lock, alarm, 5 LEDs), sensor panel |
| 2. Two-person authorization (10%) | Password in Qt + Authorize on the phone. The net thread polls the server every 500 ms and the `ioctl` is only sent after the phone authorized |
| 3. LEDs and threads (15%) | 4 status LEDs, steady and blinking; 5 POSIX threads plus the GUI thread; task parallelism (one job per thread) and data parallelism (frame N is analysed while frame N+1 is captured) |
| 4. Light sensing (15%) | LDR through the MCP3008, 5-sample average with two thresholds; night mode drives the ambient LED and starts the camera |
| 5. Vision (20%) | Camera starts with light sensing, video embedded in Qt, YOLOv8n-pose on the GPU, blue-band colour check (HSV) at the wrist keypoints, intruder decision |
| 6. Driver with black box (20%) | `vault_dev`: password `ioctl`, ring buffer in kernel memory protected by a spinlock, `read()` shown in the System Log tab |
| Bonus sensor | PIR HC-SR501, handled inside `vault_dev` through a GPIO interrupt |

## 4. Architecture

| Layer | Parts |
|---|---|
| Remote | Phone (mobile data) ↔ Python server on the VM, exposed with a `cloudflared` tunnel |
| TX2 user space | Qt console. Main thread = GUI. Workers: `camera_thread`, `vision_thread`, `sensor_thread`, `led_thread`, `net_thread` |
| Kernel | `vault_dev` (password, black box, PIR), `spi_demo` (MCP3008), `button_dev` (button IRQ), GPIO sysfs (LEDs) |
| Hardware | CSI camera, LDR + MCP3008, PIR, button, 5 LEDs |

The TX2 talks to the server at `192.168.55.100:8000` over the USB link, which does not depend on internet. Only the phone goes through the tunnel.

Shared data lives in `g_state` (`g_state_mtx`), the display frame (`g_disp_mtx`) and the latest camera frame (`g_frame_mtx` + a semaphore). No thread holds two mutexes at once, and no thread calls the GPU, a device or the network while holding one.

### What each thread does

| Thread | Job |
|---|---|
| `camera_thread` | Opens the CSI camera the first time it is needed (dusk, away mode or an unlock) and keeps the latest frame |
| `vision_thread` | Runs YOLO only when needed (guard + recent PIR motion, or waiting for the band), scores blue pixels around each wrist, decides owner vs intruder, saves the photo |
| `sensor_thread` | Every 100 ms: LDR value and night mode, PIR and lock state from `/dev/vault`, button presses, flow timers, and the final unlock `ioctl` |
| `led_thread` | Every 100 ms: turns the state into steady or blinking LEDs |
| `net_thread` | Every 500 ms: polls the server, posts unlock requests and intruder photos, applies the phone's answers |

## 5. The two flows

**Opening the vault**
1. Press 保險室解鎖, type the password, press 送出. The yellow LED blinks.
2. The phone shows the request; the family member presses Authorize.
3. The console asks for the blue band. Once the camera sees it for 1 s, the console sends `ioctl(VAULT_IOC_UNLOCK)`.
4. The driver compares the password. Correct: blue LED steady for 10 s, then it locks again. Wrong: red LED blinks.
5. Timeouts: 60 s without Authorize, or 20 s without the band, cancel the attempt.

**Night guard**
1. Dusk (ADC ≥ 3) or 離家警戒 arms the guard and starts the camera.
2. PIR motion wakes the AI for 20 s.
3. Person with the blue band: owner, no alarm. Person without it for about 10 frames: intruder, red LED blinks, photo saved and sent to the phone.
4. The phone answers "It's me" (alarm cleared) or "Alarm" (alarm stays on). The physical button also clears the alarm.
5. Everything goes into the black box.

## 6. LED meanings

| LED | GPIO | Meaning |
|---|---|---|
| LED1 green | 397 | Steady: system normal (off during an alarm) |
| LED2 yellow | 255 | Blinks 1 Hz: waiting for authorization, the band or the phone's answer |
| LED3 blue | 254 | Steady: password correct, vault open |
| LED4 red | 398 | Blinks 2.5 Hz: intruder, alarm or access denied |
| LED5 ambient | 392 | Steady at night in 回家模式; off in 劇院 and 離家 |

## 7. Wiring (TX2 J21 header)

| Function | GPIO | J21 pin | Goes to |
|---|---|---|---|
| LED1 green | 397 | 13 | 220 Ω → LED → GND |
| LED2 yellow | 255 | 15 | 220 Ω → LED → GND |
| LED3 blue | 254 | 22 | 220 Ω → LED → GND |
| LED4 red | 398 | 29 | 220 Ω → LED → GND |
| LED5 ambient | 392 | 12 | 220 Ω → LED → GND (if it stays dark: pin 40 = gpio393) |
| Button | 481 | 18 | Button to GND + 10 kΩ pull-up to 3.3 V |
| PIR HC-SR501 OUT | 298 | 31 | PIR output (3.3 V level) |
| PIR VCC | – | 2 or 4 | 5 V |
| MCP3008 CLK | 427 | 23 | MCP3008 pin 13 |
| MCP3008 DOUT | 428 | 21 | MCP3008 pin 12 |
| MCP3008 DIN | 429 | 19 | MCP3008 pin 11 |
| MCP3008 CS | 430 | 24 | MCP3008 pin 10 |
| MCP3008 VDD, VREF | – | 1 or 17 (3.3 V) | MCP3008 pins 16 and 15 |
| MCP3008 AGND, DGND | – | GND | MCP3008 pins 14 and 9 |
| LDR AO (S) | – | – | MCP3008 CH0 (pin 1) |
| LDR VCC / GND | – | 3.3 V / GND | |
| Common ground | – | 6, 9, 14, 20, 25, 30, 34 or 39 | everything |

CH1 to CH7 of the MCP3008 stay unconnected. PIR HC-SR501 settings: jumper on **H** (retrigger), time pot fully left (about 3 s), sensitivity in the middle; it needs about 60 s to settle after power-up.

### Difference from Lab 9

It is the same circuit without LED5 and the PIR:

| Function | GPIO | J21 pin |
|---|---|---|
| LED1 (level 1) | 397 | 13 |
| LED2 (level 2) | 255 | 15 |
| LED3 (level 3) | 254 | 22 |
| LED4 (level 4) | 398 | 29 |
| Button + 10 kΩ pull-up | 481 | 18 |
| MCP3008 CLK / DOUT / DIN / CS | 427 / 428 / 429 / 430 | 23 / 21 / 19 / 24 |
| LDR AO → CH0 | – | – |

In Lab 9 the LEDs meant passed levels. In the final project the same four become states: green, yellow, blue and red. So you only add LED5, the PIR (VCC to 5 V, GND, and OUT to pin 31) and, if you have them, coloured LEDs instead of the blue ones.

## 8. Running it (short version)

On the VM:
```bash
bash scripts/vm_share_internet.sh
scp -r Code nvidia@192.168.55.1:~/Final
ALPHA_PHONE_KEY=a1b2c3 bash scripts/start_server.sh     # terminal 1
bash scripts/tunnel.sh                                   # terminal 2, prints https://xxxx.trycloudflare.com
```
On the TX2 (`ssh -X nvidia@192.168.55.1`):
```bash
cd ~/Final
bash scripts/tx2_use_vm_internet.sh
bash scripts/install_qt.sh
cp ~/Lab9/yolov8n-pose.engine .
bash scripts/led_test.sh          # all 5 LEDs in order
bash scripts/pir_test.sh          # wave a hand: "MOTION"
make drivers
VAULT_PW=2580 bash scripts/setup_devices.sh
make
bash scripts/run.sh
```
On the phone: open `https://xxxx.trycloudflare.com/?k=a1b2c3` and leave it open.

The default password is `2580`. Change it with `VAULT_PW=xxxx bash scripts/setup_devices.sh`; the driver does not expose it in sysfs. If the blue band is not recognised, tune it with `--band-frac 0.08`, `--band-s 70`, or another colour with `--band-h LO,HI`.

## 9. What was verified and what was not

**Verified in the build environment:**
- The driver compiles cleanly. It was tested against kernel 6.8 headers, not 4.9; the functions it uses exist in both versions.
- The app compiles and starts without errors.
- End-to-end tests against the real server passed:
  - request → Authorize → band → `ioctl`;
  - intruder → photo on the server → "It's me" from the phone → alarm cleared;
  - a wrong device token or phone key returns 403.

  This testing found a JSON parsing bug, which is fixed.

**Not verified:** behaviour with the real camera, GPU and GPIOs of the TX2, and which physical pins **gpio392 and gpio298** are on.

**New pins to confirm first:** pin 12 (gpio392) for LED5 and pin 31 (gpio298) for the PIR were never tested in the labs. The numbers come from the TX2 J21 table as I know it and could not be checked on the board. That is why the first step is `led_test.sh` and `pir_test.sh`. If LED5 does not light, use pin 40: `--ambient-led 393`. If the PIR does not respond on pin 31, change `PIR_GPIO` in `setup_devices.sh`.
