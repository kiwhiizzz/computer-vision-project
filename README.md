# Hand Gesture Recognition with MediaPipe

A real-time computer vision demo that uses a webcam as an input device. When the app recognizes an upright closed fist, it plays the *Skuba Dance* clip and its accompanying audio while continuing to show the live camera feed.

## How the app uses AI

Google's **MediaPipe Hands** runs pretrained machine learning models locally. It finds the palm and estimates 21 landmarks for each detected hand, including the positions of the fingertips and joints. The app uses the MediaPipe Solutions Python API (`mp.solutions.hands`) and tracks up to two hands. [MediaPipe Hands documentation](https://chuoling.github.io/mediapipe/solutions/hands.html)

The team's Python code turns the predicted landmarks into a gesture and uses that gesture to trigger playback. Google supplies the pretrained models. The project implements the webcam integration, gesture rule, and audiovisual response.

## How it works

```mermaid
flowchart TD
    Start(["Start"]) --> OpenCamera["Open the default webcam"]
    OpenCamera --> CameraReady{"Webcam opened?"}
    CameraReady -->|No| CameraError["Print camera error"]
    CameraError --> End(["End"])
    CameraReady -->|Yes| Setup["Initialize MediaPipe Hands and the reaction player"]

    Setup --> Loop["Main loop"]
    Loop --> ReadFrame["Read a webcam frame"]
    ReadFrame --> FrameOK{"Frame received?"}
    FrameOK -->|No| Cleanup["Release the webcam and close OpenCV windows"]
    FrameOK -->|Yes| Prepare["Mirror the frame and convert BGR to RGB for inference"]
    Prepare --> Infer["Estimate hand landmarks with MediaPipe"]
    Infer --> HandsFound{"Any hands detected?"}
    HandsFound -->|Yes| Draw["Draw landmarks and connections"]
    Draw --> ShowHands["Show the camera preview"]
    HandsFound -->|No| ShowEmpty["Show the camera preview"]
    ShowHands --> Fingers["Check four finger positions for each detected hand"]
    Fingers --> Fist{"Is either hand a fist?"}
    Fist -->|Yes| Active{"Reaction already playing?"}
    Active -->|No| Play["Open the reaction video and start MP3 playback"]

    Active -->|Yes| Update["Update the reaction player"]
    Play --> Update
    Fist -->|No| Update
    ShowEmpty --> Update
    Update --> Playing{"Is the reaction playing?"}
    Playing -->|Yes| ReadClip["Read one frame of the reaction video"]
    ReadClip --> ClipFrame{"Video frame received?"}
    ClipFrame -->|Yes| ShowClip["Show the frame in the reaction window"]
    ClipFrame -->|No| StopClip["Release the video, close its window and reset the playback flag"]

    Playing -->|No| Escape{"Esc pressed?"}
    ShowClip --> Escape
    StopClip --> Escape
    Escape -->|No| Loop
    Escape -->|Yes| Cleanup
    Cleanup --> End
```

### Capture and hand tracking

[`camera_detector.py`](camera_detector.py) opens the default webcam and configures MediaPipe to track up to two hands, with a detection and tracking confidence threshold of 0.5. [`main.py`](main.py) initializes the webcam and the model once before entering the frame loop. For each frame, it mirrors the image for the user, then calls the detector, which converts the frame from BGR to RGB before inference and draws the returned landmarks on the preview.

### From landmarks to a fist

[`gesture_analysis.py`](gesture_analysis.py) compares the tip of each finger with its proximal interphalangeal joint (PIP), the middle joint of that finger.

| Finger | Tip landmark | PIP landmark |
| --- | ---: | ---: |
| Index | 8 | 6 |
| Middle | 12 | 10 |
| Ring | 16 | 14 |
| Little | 20 | 18 |

The image's vertical coordinate increases downwards. For example, if the index fingertip has `y = 0.30` and its PIP joint has `y = 0.45`, the tip appears above that joint and the rule marks the finger as extended. The app recognizes a fist when none of the four fingers is marked as extended. If two hands are visible, a fist from either hand can trigger the reaction.

### Playback while tracking continues

[`funny_reaction.py`](funny_reaction.py) uses OpenCV for the MP4 and pygame's mixer for the MP3. When the gesture matches and the player is idle, `main.py` starts the clip. On each loop iteration, the player reads up to one video frame and the app continues to update the webcam preview. The playback flag prevents the video from restarting on every frame while a fist is held and the clip is still playing.

## Run it locally

Use **64-bit Python 3.12**, Git, a webcam, and an audio output. The repository pins MediaPipe to `0.10.21` for the `mp.solutions.hands` API used here. The MP4 and MP3 are included in [`assets/`](assets/).

```bash
git clone https://github.com/kiwhiizzz/computer-vision-project.git
cd computer-vision-project
```

On Linux:

```bash
python3.12 -m venv .venv
source .venv/bin/activate
```

On Windows (PowerShell):

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
```

From the project root, install the dependencies and start the app:

```bash
python -m pip install -r requirements.txt
python main.py
```

## Try the demo

1. Hold an open hand upright in front of the webcam. The app draws the hand landmarks.
2. Close your fist with your knuckles pointing up. The reaction video opens and audio starts.
3. Open your hand again. The app keeps playing the current clip and waits for a fist to trigger another one.
4. Press **Esc** with an OpenCV window focused to exit.

To check landmark tracking independently of audio and video playback, run `python camera_detector.py` from the project root. The standalone viewer shows the webcam feed and overlays the landmarks on detected hands.

## Current limitations

- The gesture rule uses the image's vertical axis and skips the thumb. A rotated hand can produce a false trigger or a missed detection.
- The app checks the pose on every frame. Holding the fist through the end of playback can trigger the clip again.
- The video advances at the rate of the camera loop and the audio uses a separate player. Their timing can drift.

## What we learned

- Use landmark coordinates as inputs to application logic. The detector estimates where hand features are, and the gesture rule gives those coordinates meaning for this demo.
- Keep the model and camera alive across frames. Initializing them once lets the main loop focus on processing each incoming frame.
- Keep playback in the frame loop. Advancing the video one frame at a time lets the app continue updating the webcam while the reaction plays.

## Authors

- Ghiis Soto
- Jairo Obregón

