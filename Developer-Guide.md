# Developer Guide

Draw Studio is mainly written in **Python 3.10+**.

Main technologies:

- Python
- Tkinter + CustomTkinter
- NumPy
- Pillow
- OKLab color math
- optional CuPy/CUDA
- optional PyOpenCL
- PyInstaller
- Inno Setup
- GitHub Actions

## Run tests

```powershell
python -m unittest discover -v
python DrawBot.py --self-test
```

## Build a Windows release

```bat
Build-Release.bat
```

Build artifacts are written to `release\\`.
