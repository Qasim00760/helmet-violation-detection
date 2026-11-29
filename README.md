# Helmet Violation Detection

Finds motorcycle riders without helmets in a live camera feed or a photo, reads their number plate and lets a traffic officer confirm a numbered challan. It is the rebuilt version of my final year project (Integrated Bike Safety and Challan System). A YOLOv8 model runs in the browser, on the GPU through WebGPU where available, so photos never leave the device.

## Live Demo

https://mq-helmet-violation-detection.netlify.app/

## Tech Stack

TypeScript, React, Vite, Node.js, ONNX Runtime Web (WebGPU and WebAssembly), Tesseract.js, Vitest, Python, Ultralytics YOLOv8, ONNX, Netlify

## Getting Started

Web app (Node.js 20 or newer):

```bash
git clone https://github.com/Qasim00760/helmet-violation-detection.git
cd helmet-violation-detection/web
npm install
npm run dev
```

Open http://localhost:5173. The live camera needs localhost or HTTPS. `npm test` runs the unit tests for decoding, rider and plate matching, challan numbering and duplicate checks. `npm run build` writes the production site to `web/dist`.

Rebuild the 87 MB browser model from the trained weights (Python 3.10 or newer):

```bash
pip install -r training/requirements.txt
python training/export_onnx.py
```

The model (YOLOv8l, four classes: helmet, no helmet, rider, number plate) recorded mAP50 0.947 on its validation set at the end of training. It is weaker on general street photos, where small riders are missed, so every challan needs an officer to confirm it.

## Environment Variables

None. The app has no backend and uses no API keys; challans are stored in the browser. `.env.example` is included and explains this.

## Screenshots

![Rider without a helmet detected and a challan issued](docs/screenshots/app.jpg)

## Project Structure

```
web/          React app: detector worker, live camera, violation matching, OCR, challans and tests
training/     ONNX export script
models/       trained weights
docs/         screenshots
netlify.toml  Netlify build settings
```

Sample photos are from Unsplash (Guilherme Stecanella, Yunhao Luo, YearOne, Aldrin Rachman Pradana and Harry Feller).
