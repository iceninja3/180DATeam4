# 180DATeam4

## Programs

- `tetris.py` — Tetris game built with Pygame.
- `hand_object_detection/hand_orientation.py` — Simultaneous palm and
  selected-object tracking with approximate camera-space XYZ. Its models and
  text encoders are kept in the same folder.

MediaPipe tracks the palm, while YOLOE-26n uses the target description entered
in the terminal to detect the object and draw its bounding box. The camera feed
displays the palm and object centers, their estimated XYZ positions, and their
scalar separation when an object width is supplied. It also displays 2-D
left/right/up/down hand guidance.

## Windows camera demo with local Qwen

The Windows launcher uses the existing Ollama installation and model files in
`E:\ShoppingVision`. From PowerShell in the project directory, install the
camera and speech dependencies into the project environment once:

```powershell
py -m venv .venv  # only if .venv does not exist
.\.venv\Scripts\python.exe -m pip install opencv-contrib-python mediapipe pywin32
```

Run the demo with the laptop webcam:

```powershell
& ".\hand_object_detection\Start Camera Demo.cmd"
```

You can also double-click the launcher. The demo scans one frame and draws
numbered boxes around up to six items it can identify. Press a number in the
camera window to select that item and switch to live hand guidance. Press S to
scan again or `--object "item name"` on the command line to skip the inventory.
Start with the built-in webcam (index 0), or pass `--camera 1` for another camera. The launcher
defaults to a user-facing, mirrored preview. Use `--camera-facing away` for a
camera pointed away from you toward the item. Press Q or Esc in the camera window
to exit before starting the other model.

The launcher defaults to **4B** for shelf inventory, where a brand, variant, or
size can matter. Add `--qwen 2b` for everyday objects. For a specific shelf
product, try `--object "CeraVe AM SPF 30 facial lotion"`
with the label facing the camera. The 4B mode sends a higher-resolution image
and asks the model to verify the requested package details. Both modes skip
ambiguous matches and require two overlapping boxes before guiding to a
selected target.
Hold the camera and item steady while Qwen processes the snapshots. MediaPipe
continues drawing the hand landmarks during inference. Only boxes from the
last 2.5 seconds can drive guidance.

Qwen guidance treats the red palm center as aligned anywhere in the box or
within a 10% margin on each side. Once aligned, the margin grows to 15% to
reduce flicker near the edge. Windows speech says “Centered” once and pauses
movement cues while the hand stays in range. After one second of alignment,
it prompts you to confirm. Press Enter in the camera window once you are
holding the selected item, even if your hand covers it. Confirmation ends
guidance for that item. Press S to start another scan. Outside the box, the
demo gives one direction at a time and repeats an unchanged cue every three seconds.

### Switching to the team's camera

Keep using the laptop camera for now. When the USB camera is available, close
the demo, plug it directly into the laptop, and start the demo with its camera
index. If both are connected, try index 1 first. Windows camera order can vary.

```powershell
& ".\hand_object_detection\Start Camera Demo.cmd" --camera 1 --camera-facing away
```

Use `--camera-facing user` if you place the external camera facing you during
testing. The presentation's wearable setup places the camera on the Pi and
sends its feed over a wired network connection to the laptop. Once the Pi is
serving an OpenCV-readable stream, point the laptop launcher at the stream's
actual URL. For example, an MJPEG feed could be opened as follows:

```powershell
& ".\hand_object_detection\Start Camera Demo.cmd" --camera-stream "http://192.168.1.50:8080/stream" --camera-facing away
```

The laptop still runs Qwen, MediaPipe, and speech in both setups. The Pi stream
URL above is an example and must match the streamer running on the Pi.

## Conda setup

Create and activate a Conda environment with Python 3.11:

```bash
conda create --name tetris python=3.11 -y
conda activate tetris
```

On a laptop, install the required packages with:

```bash
python -m pip install opencv-python mediapipe numpy ultralytics pyttsx3
python -m pip install "git+https://github.com/ultralytics/CLIP.git"
```

On a Raspberry Pi 4, use the older ARM64 packages that do not require the AES
CPU feature missing from the Pi 4:

```bash
python -m pip uninstall -y mediapipe opencv-python opencv-contrib-python
python -m pip install --no-cache-dir \
  "numpy==1.26.4" \
  "opencv-contrib-python==4.10.0.84" \
  "mediapipe==0.10.15"
python -m pip install ultralytics
python -m pip install "git+https://github.com/ultralytics/CLIP.git"
python -m pip install pyttsx3
```

PyTorch, Ultralytics, and the CLIP text encoder require considerably more disk
space and memory than the previous ONNX-only detector.

## Required local models

Place both models beside `hand_orientation.py`:

- `hand_landmarker.task` — MediaPipe hand-landmark model
- `yoloe-26n-seg.pt` — default YOLOE-26 nano open-vocabulary checkpoint
- `yoloe-26x-seg.pt` — optional extra-large checkpoint

The script requires the selected YOLOE-26 checkpoint to exist locally. With an
internet connection, download it once from inside the detection directory:

```bash
cd hand_object_detection
python -c "from ultralytics import YOLOE; YOLOE('yoloe-26n-seg.pt')"
```

The first text-prompt run also downloads and caches the approximately 254 MB
`mobileclip2_b.ts` text encoder. Finish these downloads before disconnecting
the Pi from the internet. The default detection input size is 320 by 320 pixels.
To try the larger checkpoint without editing the code, run with
`--object-model yoloe-26x-seg.pt`.

Unlike the previous COCO model, YOLOE-26 accepts descriptions that are not
part of a fixed 80-class list. For example:

```bash
python hand_orientation.py --laptop \
  --object "red medicine bottle" \
  --object-width-cm 6
```

## Running the detector

On a Mac:

```bash
cd /Users/jiali/180DATeam4/hand_object_detection
conda activate tetris
python hand_orientation.py --laptop
```

The default `--camera-facing away` mode is for the external webcam pointing in
the same direction as the user, toward the product. When validating with a
laptop camera that faces the user, select the opposite horizontal orientation:

```bash
python hand_orientation.py --laptop --camera-facing user
```

On a Raspberry Pi:

```bash
cd ~/180DATeam4/hand_object_detection
conda activate tetris
python hand_orientation.py --pi
```

Before the camera opens, the program asks only for the target description:

```text
Object to detect: bottle
```

With no width, object detection and the bounding box still work, but object XYZ
and palm-to-object distance are unavailable. Supply a width only when those
metric estimates are needed by using `--object-width-cm`:

```bash
python hand_orientation.py --pi --object bottle --object-width-cm 7
```

Both modes default to Logitech camera index 0. Override it when necessary:

```bash
python hand_orientation.py --laptop --camera 1
python hand_orientation.py --pi --camera 1
```

## Detection and XYZ

For the palm, the red marker is the centroid of the wrist and the four finger
MCP knuckles. MediaPipe world landmarks and OpenCV `solvePnP` estimate the
palm's position relative to the camera.

For the target object, YOLOE-26 converts the description to a text embedding,
produces candidate detections, and selects the strongest matching bounding box.
The script uses its boxes and ignores its optional segmentation masks. The
green box and marker show the detected object. If a real width is supplied, its
depth is estimated from that width and its apparent bounding-box width:

```text
Z = focal_length_pixels * real_object_width / bounding_box_width_pixels
```

Without a supplied width, the program still displays the detected object's box
and center. When a width is supplied and both are detected, it also displays
the object XYZ and straight-line palm-to-object distance.

## On-screen guidance

The program compares the displayed palm center with the center of the detected
object's bounding box. A circle around the object shows the alignment radius.
Outside that circle, the display gives one or two directions such as:

```text
MOVE HAND: RIGHT | DOWN
```

The instruction prioritizes horizontal movement. It adds `UP` or `DOWN` only
when the palm's vertical offset is larger than the circle radius, meaning that
moving directly left or right cannot bring the palm center into the circle.

Once the palm center enters the circle, the display changes to:

```text
ALIGNED: MOVE FORWARD / REACH
```

The object is assumed to remain stationary. After at least one successful
detection, the program retains the last object box and center if the hand
occludes it. A yellow box labeled `last known` indicates that cached position,
and guidance continues toward it. Detecting the object again refreshes the
position; restarting the program clears it.

Horizontal command labels use the face-relative convention: the calculated
`LEFT` correction is announced as `RIGHT`, and `RIGHT` is announced as `LEFT`.
`--camera-facing away` is the default product-facing webcam orientation; use
`--camera-facing user` when the camera points back at the user.
Product-facing `away` mode is unmirrored, so physical rightward movement appears
rightward on screen. User-facing mode uses a mirrored preview. The preview
setting does not change guidance. The default circle radius is 7.5% of the
shorter frame dimension. Change it with:

```bash
python hand_orientation.py --laptop \
  --object bottle \
  --guidance-radius 0.08
```

Guidance is displayed silently by default. Add `--speak-guidance` to speak only
the actionable directions. Waiting/status text is not spoken. The current
instruction is spoken immediately and then repeated every 1.8 seconds. A
direction change does not bypass that interval. Guidance is announced using
macOS `say` on a laptop or eSpeak on the Raspberry Pi. Entering the aligned
state is the exception: `reach forward` is spoken immediately, then follows the
normal 1.8-second repeat interval. The first fresh target detection also says
`object detected`. That message is re-armed only after a visible hand disappears
and is spoken once when the object is freshly detected again:

```bash
python hand_orientation.py --pi \
  --object bottle \
  --speak-guidance
```

On Raspberry Pi OS, install the eSpeak backend if text-to-speech cannot
initialize:

```bash
sudo apt install espeak-ng libespeak1
```

Object detection runs every third camera frame by default to reduce Raspberry
Pi load. Change the interval with `--object-every`; using `1` detects on every
frame but may cause substantial lag:

```bash
python hand_orientation.py --pi \
  --object bottle \
  --object-width-cm 7 \
  --object-every 1
```

## Coordinate system

Both estimates use the same camera-centered convention:

- Origin: camera optical center at the lens
- `+X`: camera-left
- `+Y`: camera-up
- `+Z`: forward from the camera into the scene
- Units: meters

Inference always uses the raw camera image, so XYZ signs and guidance do not
change with the preview. Product-facing `away` mode displays the raw preview.
User-facing mode mirrors the preview unless `--no-mirror` is supplied.

The Logitech C270's nominal 55-degree diagonal field of view is used by
default. Override it for another camera:

```bash
python hand_orientation.py --laptop --diagonal-fov 55
```

When a width is supplied, print palm XYZ, object XYZ, and scalar separation as
CSV-style terminal output:

```bash
python hand_orientation.py --pi \
  --object bottle \
  --object-width-cm 7 \
  --print-xyz
```

The program detects up to four hands and selects the hand with the largest
visible palm span. Hands smaller than 10% of the frame are ignored so that a
distant person's hand is less likely to be selected:

```bash
python hand_orientation.py --pi \
  --object bottle \
  --object-width-cm 7 \
  --min-hand-size 0.15
```

## Accuracy and safety limits

The C270 is a monocular RGB camera and does not measure depth. Palm depth is
inferred from MediaPipe's estimated hand scale. Object depth is available only
when a width is supplied and is inferred from that width. Rotation, partial
occlusion, inaccurate product dimensions, lens distortion, and camera
calibration errors can all produce incorrect XYZ values.

This prototype must not be treated as safety-grade positioning or used by
itself for navigation or obstacle avoidance. A calibrated stereo/depth camera
and independent safety checks are recommended before it is used as an
assistive grabbing system. Entering the 2-D alignment circle does not verify
object depth, a clear path, or that the object is safely within reach. Moving
the object or camera while a cached position is in use makes the guidance stale.

Press `q` or Escape to quit. When finished, leave Conda with:

```bash
conda deactivate
```
