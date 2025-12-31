# Installation Guide

This guide will help you set up NC-KTV on your Windows system.

## 📋 Requirements

- **Operating System**: Windows 10 or 11 (64-bit)
- **Python**: 3.10+ (Recommended: use the included `python_embed` if available)
- **FFmpeg**: Required for audio/video processing.
- **GPU (Optional but Recommended)**: NVIDIA GPU with CUDA support for faster vocal separation and transcription.

## 🔧 Step-by-Step Setup

### 1. FFmpeg Installation
NC-KTV requires FFmpeg to be installed and added to your system PATH.
- Download from [ffmpeg.org](https://ffmpeg.org/download.html).
- Or use the included `ffmpeg` folder if pre-configured.

### 2. Python Dependencies
If you are using your own Python environment, install the requirements:
```bash
pip install -r requirements.txt
```

### 3. GPU/CUDA Setup (for Whisper & UVR)
To leverage GPU acceleration, install the appropriate version of PyTorch with CUDA support.
Example for CUDA 11.8:
```bash
pip install torch torchaudio --index-url https://download.pytorch.org/whl/cu118
```

### 4. Machine Learning Models
Small models will be downloaded automatically on first run. For high-quality vocal separation, ensure you have sufficient disk space for UVR models.

## 🚀 Launching the App
Run the PowerShell script in the root directory:
```powershell
./"Launch NC-KTV.ps1"
```
Or run directly:
```bash
./python_embed/python.exe main.py
```
