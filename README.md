# Edu Connect - Presentation Engine

A standalone Python microservice that programmatically generates highly-styled, dynamic PowerPoint presentations from plain text using `python-pptx`. 

## Features
* **Pure-Code Rendering:** Generates native PPTX files without requiring external template files.
* **Dynamic Theming:** Uses an external `config.json` to handle Light/Dark modes and infinite color palettes.
* **Smart Layouts:** Automatically handles title slides, content formatting, and typography.

## Setup Instructions
1. Clone the repository.
2. Create a virtual environment: `python -m venv venv`
3. Activate the environment and install dependencies:
   `pip install -r requirements.txt`

## Usage
Run the generator from the command line:
`python ppt_generator.py --input dummy.txt --output Lecture.pptx --theme "Cyber Blue (Dark)"`