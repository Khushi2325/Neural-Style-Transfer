# Neural Style Transfer

A Flask web application for neural style transfer using an AdaIN-based PyTorch model. The app lets you upload a content image and a style image, then generates a stylized output that blends the structure of the content image with the visual texture of the style image.

## What It Does

- Upload a content image and a style reference image.
- Adjust the style strength using a slider.
- Generate a stylized result using the trained encoder/decoder model.
- Preview the uploaded images and download the generated output.
- View sample inputs and outputs from the included examples.

## Tech Stack

- Python
- Flask
- PyTorch
- Torchvision
- Pillow
- Bootstrap

## Project Structure

```text
.
+-- NST_Code/
|   +-- app.py
|   +-- train.py
|   +-- vgg_normalised.pth
|   +-- experiment/final_exp/decoder_final.pth
|   +-- templates/index.html
|   +-- static/uploads/
|   +-- content_data/
|   +-- style_data/
|   +-- examples/
|   +-- utils/
+-- Demo_IO_Images/
+-- requirements.txt
+-- Procfile.txt
+-- README.md
```

## Setup

Python 3.11 is recommended for this project because the pinned PyTorch version in `requirements.txt` works cleanly with it.

Create a virtual environment:

```bash
py -3.11 -m venv .venv311
```

Activate it on Windows:

```bash
.venv311\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

## Running the App

Run the Flask app from inside the `NST_Code` directory:

```powershell
cd NST_Code
..\.venv311\Scripts\python.exe app.py
```

Then open:

```text
http://localhost:5000
```

## How to Use

1. Choose a content image.
2. Choose a style image.
3. Set the style strength.
4. Click `Transfer Style`.
5. Download the generated result after processing finishes.

## Model Files

The app expects these model files to be present:

- `NST_Code/vgg_normalised.pth`
- `NST_Code/experiment/final_exp/decoder_final.pth`

These are loaded when the Flask app starts, so the server may take a few seconds to become ready.

## Notes

The current app focuses on the neural style transfer workflow. Some navigation items such as `Sign In`, `Gallery`, `Pricing`, and footer links are placeholders in the UI and do not currently connect to separate Flask routes.

Generated and uploaded images are saved in:

```text
NST_Code/static/uploads/
```

## Deployment

The included `Procfile.txt` contains a Gunicorn command for deployment-style environments:

```text
web: gunicorn --bind :$PORT app:app
```

For local development on Windows, running `app.py` directly is simpler and works well.
