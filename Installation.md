# Installation

## Source ZIP requirements

- Windows 10 or Windows 11, 64-bit
- Python 3.10 or newer
- Internet access during the first dependency installation
- The entire ZIP extracted to a normal writable folder

Do **not** run Draw Studio directly from inside the ZIP archive.

## Starting the source build

Run:

```bat
Start.bat
```

On first launch, Draw Studio creates a private `.venv`, installs the required Python packages and checks optional GPU acceleration.

Main dependencies include:

- Python
- NumPy
- Pillow
- CustomTkinter / Tkinter
- keyboard
- tkinterdnd2
- requests
- qrcode

## Packaged EXE

A packaged `DrawStudio.exe` does not require a separate Python installation.

## Gartic Phone extra requirement

Gartic Phone requires **Google Chrome** and **Artist Tools for Gartic Phone**:

https://chromewebstore.google.com/detail/artist-tools-for-gartic-p/jimdddbdlngpncjdbfggmjieegcnjcbd
