# PowerPoint Generator AI Agent

This project is a Jupyter notebook that generates PowerPoint presentations with Google Gemini. It creates a slide outline, builds `.pptx` files with `python-pptx`, and can optionally fetch supporting images from Pexels for image-rich slides.

## What It Does

- Generates a slide-by-slide outline from a topic using Gemini.
- Creates title, content, and image slides in PowerPoint format.
- Downloads relevant stock images from Pexels when image slides are requested.
- Saves the finished presentation as a `.pptx` file.

## Requirements

- Python 3.9 or newer
- Google Gemini API key
- Pexels API key

## Install Dependencies

The notebook installs the required packages in a code cell, but you can also install them manually:

```bash
pip install google-generativeai python-pptx Pillow requests python-dotenv
```

## Setup

Create a `.env` file in the project folder and add your API keys:

```env
GEMINI_API_KEY=your_gemini_api_key_here
PEXELS_API_KEY=your_pexels_api_key_here
```

You can get a Gemini API key from the Google AI Studio / MakerSuite console, and a Pexels API key from the Pexels developer portal.

## How To Use

1. Open `PowerPoint_Generator_AI_Agent_with_LLMs.ipynb` in Jupyter, VS Code, or another notebook environment.
2. Run the dependency installation and import cells.
3. Set your API keys in the notebook or `.env` file.
4. Create a `PPTGenerator` instance with your Gemini API key.
5. Set the presentation topic and number of slides.
6. Run the generation cell to produce a `.pptx` file.

Example:

```python
topic = "Artificial Intelligence in Healthcare"
num_slides = 6
output_file = generator.generate_presentation(topic, num_slides, "ai_healthcare.pptx")
```

## Output

By default, the notebook writes the presentation to the current working directory. You can change the output filename when calling `generate_presentation`.

## Notes

- The notebook expects the Gemini API key to be available before `PPTGenerator` is created.
- Image downloads depend on the Pexels API being available and returning matching photos.
- If no image is found, the notebook still generates the presentation without that image.

## Project Files

- `PowerPoint_Generator_AI_Agent_with_LLMs.ipynb`: main notebook that contains the generator implementation and example usage.

## Troubleshooting

- If you see a `Gemini API Key not there` error, confirm that `GEMINI_API_KEY` is set correctly.
- If images are not appearing, confirm that `PEXELS_API_KEY` is valid and that the Pexels API request is succeeding.
- If the notebook cannot import a package, rerun the install cell or install the dependencies manually.
# Powerpoint Generator AI Agent

