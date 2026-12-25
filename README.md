# Adaptive Speech Enhancement (DSP Engine & Web Studio)

Single-channel speech enhancement system built from scratch in **Python (NumPy)** and **JavaScript (Web UI)** without external FFT or speech enhancement libraries.

- **Author:** [Rana Ahmed ElAhmedy](https://github.com/rana337)
- **Live Web App:** https://rana337.github.io/Adaptive-Speech-Enhancement/

## Overview

This project reduces stationary and variable background noise (such as rain and traffic) from noisy speech recordings using a custom Digital Signal Processing (DSP) pipeline, without requiring a separate noise reference input.

It includes:
1. **Python DSP CLI & Engine (`main.py`)**: Batch noise reduction, WAV I/O (8/16/24/32-bit PCM), SNR & Log-Spectral Distance (LSD) evaluation, and benchmarking.
2. **Client-Side Web Studio (`index.html`, `web/dsp.js`, `web/app.js`, `web/styles.css`)**: Runs the full DSP pipeline directly in the browser with microphone recording, sample demos, multi-scenario benchmarking, blinded A/B listening tests, and DSP self-checks.

## Implemented DSP Pipeline (From Scratch)

- **Framing & Windowing:** 25 ms frames, 10 ms hop, Hamming window.
- **Frequency Transform:** Custom Radix-2 FFT and IFFT + STFT / ISTFT implemented directly in NumPy and vanilla JavaScript.
- **Noise Estimation:** Simple initial noise floor estimation and block-adaptive noise tracking (`BLOCK = 128`, `QUIET_PERCENTILE = 15`) for non-stationary traffic noise.
- **Spectral Subtraction:** Spectro-temporal spectral subtraction (`ALPHA = 5.0`, `BETA = 0.005`) with musical-noise suppression.
- **Quality Metrics:** Segmental/global Signal-to-Noise Ratio (SNR) and Log-Spectral Distance (LSD).

## Evaluation Results

- **Stationary Noise (`noisy_rain.wav`):** SNR improved from `8.10 dB` to `13.72 dB` (`+5.62 dB`).
- **Variable Traffic Noise (`noisy_traffic.wav`):** SNR improved from `6.78 dB` to `10.74 dB` (`+3.96 dB`).

## Running Locally

### Option 1: Web UI
Open `index.html` over any static local server (or visit the [Live Web App](https://rana337.github.io/Adaptive-Speech-Enhancement/)):
```bash
python -m http.server 8000
```

### Option 2: Python CLI
```bash
pip install numpy
python main.py
```

## Project Files

- `index.html`, `web/` - Client-side Adaptive Speech Enhancement Studio (UI + JS DSP engine)
- `main.py` - Python DSP implementation, evaluation, and CLI
- `noisy_rain.wav`, `clean_reference.wav` - Stationary noise test sample and reference
- `noisy_traffic.wav`, `clean_reference_traffic.wav` - Variable traffic noise sample and reference
