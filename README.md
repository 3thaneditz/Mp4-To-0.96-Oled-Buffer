[![Build Status](https://img.shields.io/badge/BUILD-DONE-green?style=for-the-badge)](#current-progress)
[![Python](https://img.shields.io/badge/python-3.10+-blue?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![CustomTkinter](https://img.shields.io/badge/UI-CustomTkinter-2b2b2b?style=for-the-badge)](#about)
[![Tkinter](https://img.shields.io/badge/File_Importing-Tkinter-2b2b2b?style=for-the-badge)](#about)
[![FFMPEG](https://img.shields.io/badge/Video-FFMPEG-red?style=for-the-badge)](#about)

## Current Progress

- UI 🟢
- Video Conversion 🟢
- Frame Dithering 🟢
- To Binary Buffer 🟢


## About

> This project is made in Python using the `CustomTkinter` library for the UI, `Tkinter` for the file importing aspect, and `FFMPEG` for video manipulation. 

## How it works

After running `gui.py`, a ui is opened where you can import an mp4 file. `FFMPEG` is used to convert the video to 15fps frames then the Floyd-Steinberg dithering algorithm is used to convert the frames into black and white while it looks like there are shades of grey. After this, the converted frames are put into a binary buffer (.bin) that the SSD1306 display can use.

> This project does not include a script to run the video on an esp32, pi, or arduino device so you will have to code this yourself.