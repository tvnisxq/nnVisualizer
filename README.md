Neural Network Visualizer (Python)

This repository contains a JavaScript neural network visualizer (original web version) and a Python/Tkinter port `neural_visualizer.py` that replicates the same behavior.

Files created:
- `neural_visualizer.py`: Standalone Tkinter application showing the 4-input neural network and decision logic.

HD Visualizer (PySide6)

I also added a higher-definition, more aesthetic visualizer that uses Qt (PySide6):

- `neural_visualizer_hd.py`: High-DPI, modern visuals (gradients, glow, smoother interactions). Requires PySide6.
- `requirements.txt`: lists PySide6.

How to run

1. Make sure you have Python 3 installed (Python 3.7+ recommended). Tkinter is included with standard Python installers on Windows/macOS. On some Linux distros you may need to install a package like `python3-tk`.

2. From the project root folder run (Windows cmd.exe):

```cmd
python neural_visualizer.py
```

3. The GUI will open. Adjust the sliders for Weather, Budget, Free Time and Mood. The app shows the weighted sum and whether the network says "Go on the trip!" or "Stay home this time". Visual nodes and connections change to reflect the input intensities.

Notes

- This is a visual, single-layer perceptron with a step activation (threshold = 5.0), using the same weights as the original JS example.
- No external packages required (Tkinter used). If Tkinter isn't available, install it using your OS package manager (e.g., `sudo apt install python3-tk` on Debian/Ubuntu).

HD Visualizer (optional)

1. Install dependencies (Windows cmd.exe):

```cmd
pip install -r requirements.txt
```

2. Run the HD visualizer:

```cmd
python neural_visualizer_hd.py
```

If PySide6 fails to install or you prefer no external deps, continue using `neural_visualizer.py` (Tkinter) which requires no pip installs on most systems.