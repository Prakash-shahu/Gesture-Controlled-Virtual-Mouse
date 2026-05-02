# Gesture-Controlled Virtual Mouse (Proton)

This repository contains a local implementation of a gesture- and voice-controlled virtual mouse and assistant. It provides a small Eel-based UI, computer-vision gesture controls, and voice commands for common system actions.

What this repo includes
- Eel GUI and web assets: `src/app.py` and `src/web/`
- Voice assistant and command handling: `src/Proton.py`
- Gesture recognition modules using OpenCV / MediaPipe: `src/Gesture_Controller*.py`
- Helper utilities for system control (pyautogui, pycaw, keyboard control)

Important notes
- Native packages like `numpy`, `opencv-python`, and `mediapipe` require platform-specific wheels or a C/C++ build toolchain. On Windows the easiest path is using `conda` (conda-forge) to install prebuilt binaries.

## Quick Start (recommended — conda)

1. Install Miniconda or Miniforge: https://docs.conda.io/
2. Create and activate the environment (Python 3.10 recommended):

```powershell
conda create -n gcvm python=3.10 -c conda-forge -y
conda activate gcvm
```

3. Install native packages and then the Python requirements:

```powershell
conda install -n gcvm -c conda-forge numpy=1.19.3 opencv=4.5.3 mediapipe=0.8.6.2 -y
pip install -r requirements.txt
```

4. Launch the app (Eel will open a small Chrome window):

```powershell
python src/app.py
```

If Eel doesn't open a Chrome window automatically, you can open the served page manually at `http://localhost:27005/`.

## Quick UI Preview (no backend)

To preview the web UI without running the Python backend:

```powershell
cd src/web
python -m http.server 8000 --bind 127.0.0.1
# Then open http://127.0.0.1:8000/ in your browser
```

## Example Commands (typed or spoken)

Use commands prefixed with `proton` (see `src/Proton.py` for the full list):
- `proton hello`
- `proton time` / `proton date`
- `proton search cats`
- `proton launch gesture recognition`
- `proton stop gesture recognition`
- `proton list` (file explorer) — then `proton open 3` to open item 3

When the backend is running the UI input field accepts typed commands; microphone input will be used for voice commands if available.

## Troubleshooting
- If `pip install -r requirements.txt` fails while building `numpy`/`opencv`, use the conda method above or install Microsoft Visual C++ Build Tools.
- If PowerShell blocks activation scripts, run the venv python directly without activation:

```powershell
.\.venv\Scripts\python.exe src\app.py
```

## Development
- Primary entrypoint: `src/app.py`
- Voice logic: `src/Proton.py`
- Web UI: `src/web/index.html`

## License
This repository retains the original `LICENSE` file. See the license file in the project root for details.

If you want a different README voice (shorter, more technical, or claiming a specific author), tell me the exact phrasing and I will update it.
