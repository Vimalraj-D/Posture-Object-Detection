# Object Detection using YOLO

A Python-based object detection system using YOLOv8 for detecting objects in images and videos.

## Features

- **Image Detection**: Detect objects in static images
- **Video Detection**: Real-time object detection in video files
- **Live Preview**: View detection progress while processing videos
- **Multiple Format Support**: Works with various image and video formats
- **Detection Summary**: Displays counts of detected objects by category

## Requirements

- Python 3.7 or higher
- pip package manager

## Installation

1. **Clone or download this repository**

2. **Install required packages**

   Run the following command in your terminal:

   ```bash
   pip install ultralytics opencv-python-headless pillow numpy matplotlib ipython
   ```

   If you encounter permission errors, use:

   ```bash
   pip install ultralytics opencv-python-headless pillow numpy matplotlib ipython --break-system-packages
   ```

## Usage

### Running in Jupyter Notebook

1. **Open the notebook**

   ```bash
   jupyter notebook object_detection.ipynb
   ```

2. **Configure input path**

   In the configuration cell, update the `INPUT_PATH` variable with your file path:

   ```python
   INPUT_PATH = "path/to/your/image_or_video.mp4"
   ```

3. **Run all cells**

   Execute all cells sequentially (Cell → Run All)

### Running as Python Script

If you want to convert the notebook to a Python script:

1. **Extract the code cells** or use:

   ```bash
   jupyter nbconvert --to script object_detection.ipynb
   ```

2. **Run the script**

   ```bash
   python object_detection.py
   ```

## Supported File Formats

### Images
- `.jpg`, `.jpeg`
- `.png`
- `.bmp`
- `.webp`

### Videos
- `.mp4`
- `.avi`
- `.mov`
- `.mkv`
- `.flv`

## Configuration Options

### Input/Output Paths

```python
INPUT_PATH = "path/to/input/file"      # Your input image or video
OUTPUT_IMAGE = "output_image.jpg"       # Output for images
OUTPUT_VIDEO = "output_video.mp4"       # Output for videos
```

### Detection Parameters

In the detection functions, you can adjust:

- **Confidence threshold**: `conf=0.5` (range: 0.0 to 1.0)
  - Higher values = fewer but more confident detections
  - Lower values = more detections but may include false positives

```python
results = model(img, conf=0.5)  # Adjust confidence threshold here
```

### YOLO Model Variants

You can use different YOLO models for speed vs accuracy tradeoffs:

```python
model = YOLO('yolov8n.pt')  # Nano - fastest, least accurate
model = YOLO('yolov8s.pt')  # Small
model = YOLO('yolov8m.pt')  # Medium
model = YOLO('yolov8l.pt')  # Large
model = YOLO('yolov8x.pt')  # Extra large - slowest, most accurate
```

## Example Workflow

1. **Install dependencies** (one-time setup)
2. **Update INPUT_PATH** to your file
3. **Run the notebook** cells in order
4. **View results**:
   - Live preview during processing (for videos)
   - Detection summary in console
   - Annotated output saved to disk

## Output

### For Images
- Annotated image saved to `output_image.jpg`
- Visual display in notebook
- Console summary of detected objects

### For Videos
- Annotated video saved to `output_video.mp4`
- Live preview during processing (every 10 frames)
- Progress updates every 30 frames
- Final processing statistics

## Troubleshooting

### File Not Found Error
- Ensure the file path is correct
- Use absolute paths or ensure relative paths are correct
- Check that the file exists at the specified location

### Model Download Issues
- First run will download the YOLO model (~6MB for yolov8n.pt)
- Ensure you have internet connection
- Model is cached locally after first download

### Memory Issues with Large Videos
- Use a smaller YOLO model (yolov8n.pt)
- Process videos in chunks
- Reduce video resolution before processing

### Slow Processing
- Use a smaller YOLO model (n < s < m < l < x)
- Increase confidence threshold to reduce detections
- Disable live preview: `detect_objects_video(..., show_live=False)`

## Performance Tips

- **For faster processing**: Use `yolov8n.pt` model
- **For better accuracy**: Use `yolov8x.pt` model
- **GPU acceleration**: Install `torch` with CUDA support for GPU processing
- **Batch processing**: Process multiple frames at once (requires code modification)

## Credits

- **YOLO (You Only Look Once)**: Ultralytics YOLOv8
- **Object Detection Framework**: OpenCV, PyTorch

## License

This project uses open-source libraries. Please check individual library licenses for details.

## Support

For issues or questions:
- Check the troubleshooting section above
- Review Ultralytics YOLOv8 documentation: https://docs.ultralytics.com/
- Check OpenCV documentation: https://docs.opencv.org/