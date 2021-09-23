Perform computer vision tasks on images and videos. Using my own trained models from another repositories. Support image classification, object detection, object tracking.

This is only for fun, I want to test out my deep learning models.


## Usage

```python
import discord

# Call API
response = get_detection_prediction(image_url)

# Construct discord File from buffer and filename
buffer, filename = response
response = discord.File(buffer, filename)
```

- To train models, see [my template](https://github.com/kaylode/custom-template)
