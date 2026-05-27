# Rotate Video 90 Degrees with FFmpeg

This repository contains a small Jupyter notebook for rotating an MP4 video by 90 degrees using FFmpeg through the `ffmpeg-python` package.

It is useful when video recordings are saved in the wrong orientation and need to be converted before analysis, annotation, or presentation.

## Main File

- `rotate90vedio.ipynb`: notebook that checks whether the input video exists, applies a 90-degree rotation, and exports a corrected video file.

## Features

- Rotate a video 90 degrees clockwise.
- Change one parameter to rotate 90 degrees counterclockwise.
- Overwrite the output file automatically when re-running the notebook.
- Use FFmpeg for fast video processing without manually opening a video editor.

## Requirements

Install the Python package:

```bash
pip install ffmpeg-python
```

FFmpeg must also be installed on your computer and available from the command line:

```bash
ffmpeg -version
```

If this command is not recognized, install FFmpeg first and add it to your system `PATH`.

## Usage

Open the notebook:

```bash
jupyter notebook rotate90vedio.ipynb
```

Edit the input and output filenames:

```python
input_file = "input_video.mp4"
output_file = "output_horizontal.mp4"
```

Then choose the rotation direction by changing the `transpose` value:

```python
stream = ffmpeg.filter(stream, "transpose", 1)
```

Common options:

```text
transpose=1  clockwise 90 degrees
transpose=2  counterclockwise 90 degrees
```

Run the notebook cell. If the input file exists and FFmpeg is installed correctly, the rotated video will be saved to `output_file`.

## Notes

- Put the input video in the same folder as the notebook, or use a full file path.
- The current notebook is configured for one example MP4 filename; update it before running on your own video.
- The notebook uses `overwrite_output=True`, so an existing output file with the same name will be replaced.

## GitHub Description

Jupyter notebook for rotating videos 90 degrees using FFmpeg and ffmpeg-python.
