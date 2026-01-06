# Web Audio Guitar Tuner

A browser-based guitar tuner built using the Web Audio API.  
This project captures live microphone input, analyzes pitch in real time, and displays the detected note to help tune a guitar.

The goal of this project is to explore real-time audio processing in the browser while building something practical and easy to understand.



## Features

- Real-time microphone input using the Web Audio API
- Pitch detection from live audio
- Displays detected note and frequency
- Runs entirely in the browser (no backend required)
- Lightweight and beginner-friendly implementation



## Technologies Used

- JavaScript
- Web Audio API
- HTML5
- CSS



## How It Works

1. The browser requests access to the microphone.
2. Audio input is captured using the Web Audio API.
3. The incoming signal is sampled and analyzed to detect its fundamental frequency.
4. The detected frequency is mapped to the closest musical (MIDI) note.
5. The current note and tuning information are displayed to the user.

This project focuses on clarity and correctness rather than extreme optimization.



## Usage

1. Clone or download the repository.
2. Open `guitartunerV1.html` in a web browser (chrome or firefox are recommended).
3. Allow microphone access when prompted for permission.
4. Place the microphone near the sound source, to see the detected note being played.

> Note: For best results, use a quiet room and pluck one string at a time.



## Project Motivation

This project was created as a learning exercise for myself to:

- Understand how real-time audio input works in the browser
- Explore basic digital signal processing concepts
- Build a practical, user-facing tool with minimal dependencies
- Develop scripting competency in HTML
- Understand how generative AI can be used to develop software

It also serves as a small portfolio project demonstrating problem-solving, API usage, and iterative development.



## Improvements (coming soon!)

- Visual tuning meter (sharp / flat indicator)
- Support for alternate tunings
- Improved pitch detection accuracy
- Mobile UI optimizations
- Noise filtering for louder environments



## Legal/Risk Disclaimer

This tuner is intended for educational and casual use.  
For studio or performance-level accuracy, a dedicated hardware tuner is recommended. The author assumes no responsibility for damage to systems caused by using this tool.



## Author

Clyde V.  
Entry-level IT / Technical Support  
Interest areas: systems, troubleshooting, and practical software projects