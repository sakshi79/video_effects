# Real-Time Video Effects

A real-time webcam video processing application built with **C++** and **OpenCV**. Apply image filters and effects to your live camera feed with keyboard shortcuts, including face detection, edge detection and face-aware effects. Check out a web version of the app [here](https://sakshi79.github.io/faceapp.html).

Built as a project for CS 5330 (Pattern Recognition and Computer Vision) at Northeastern University.

<p align="center">
  <img src="assets/web_demo.png" width="100%" alt="Browser version running gradient magnitude and face lock on a live webcam">
  <br><sub><i>Live in the browser: gradient magnitude + face lock on my webcam. <a href="https://sakshi79.github.io/faceapp.html">Try it here</a>.</i></sub>
</p>

---

## Features

| Key | Effect                              |
| --- | ----------------------------------- |
| `g` | Grayscale                           |
| `h` | Custom grayscale (own channel weights) |
| `p` | Sepia tone                          |
| `b` | 5×5 Gaussian blur                   |
| `x` | Sobel X (horizontal edge detection) |
| `y` | Sobel Y (vertical edge detection)   |
| `m` | Gradient magnitude                  |
| `l` | Blur & quantize                     |
| `f` | Face detection (Haar cascade)       |
| `n` | Negative / color inversion          |
| `e` | Emboss                              |
| `r` | Blur background, keep face sharp    |
| `c` | Colorize detected face region       |
| `w` | Halo & sparkles on face             |
| `s` | Save current frame to file          |
| `q` | Quit                                |

<p align="center">
  <img src="assets/effects_strip.png" width="70%" alt="Emboss and color-face effects">
  <br><sub><i>Left: emboss. Right: colorized face on a grayscale frame. Demo frames: filters applied to a public YouTube comedy reel.</i></sub>
</p>

**Performance:** the 5×5 Gaussian kernel is the outer product of `[1 2 4 2 1]` with itself, so the optimized blur runs it as two separable 1×5 passes (10 taps per pixel instead of 25) with row-pointer access instead of per-pixel `at<>()`. It runs about 6× faster than the naive 2D version (0.79 s → 0.13 s per image).

---

## Prerequisites

### C++ Compiler

A C++17-compatible compiler such as `g++`:

```bash
g++ --version
```

### CMake (3.10+)

```bash
cmake --version
```

### OpenCV (development version)

On Ubuntu/Debian:

```bash
sudo apt update
sudo apt install libopencv-dev
```

Verify:

```bash
pkg-config --modversion opencv4
```

---

## Build

From the project root directory:

```bash
mkdir build
cd build
cmake ..
make
```

This produces the executable at:

```
build/realtime_effects
```

---

## Run

From the `build/` directory:

```bash
./realtime_effects
```

The application opens your default webcam (device `0`) and displays a live preview window. Use the keyboard shortcuts listed above to toggle effects on and off in real time.

---

## Project Structure

```
video_effects/
├── CMakeLists.txt          # Build configuration
├── vidDisplay.cpp          # Main loop: webcam capture & keyboard input
├── filter.cpp              # Image filter implementations
├── filter.h                # Filter function declarations
├── assets/
│   ├── web_demo.png        # README image: browser demo
│   └── effects_strip.png   # README image: emboss + color face
└── faceDetect/
    ├── faceDetect.cpp      # Face detection logic
    ├── faceDetect.h
    ├── showFaces.cpp
    └── haarcascade_frontalface_alt2.xml   # Haar cascade model
```

---

## Notes

- Multiple effects can be toggled on simultaneously and are applied in sequence.
- Face-aware effects (`r`, `c`, `w`) run face detection internally each frame.
- Press `s` to save a snapshot; the filename reflects the currently active filter.

---

## Acknowledgements

- Face detection uses OpenCV's pretrained Haar cascade (`haarcascade_frontalface_alt2.xml`), distributed under OpenCV's license, which is kept in the file header.
- Built with [OpenCV](https://opencv.org).

---

## Citation

```bibtex
@software{bhatia2026videoeffects,
  author = {Bhatia, Sakshi},
  title  = {Real-Time Video Effects},
  year   = {2026},
  url    = {https://github.com/sakshi79/video_effects}
}
```