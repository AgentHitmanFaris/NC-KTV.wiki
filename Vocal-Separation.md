# Vocal Separation (UVR)

NC-KTV integrates **Audio-Separator** to provide state-of-the-art vocal separation using UVR (Ultimate Vocal Remover) models.

## 🤖 Supported Models

The application supports various models optimized for different use cases:
- **VR Architecture**: Best for older recordings or specific stems.
- **MDX-Net**: High-performance models (e.g., Kim_Vocal_2, MDX-V5).
- **Demucs**: Great for full stem separation (Drums, Bass, Other, Vocals).

## 🏃 Performance Tips

- **GPU Acceleration**: Always use CUDA if you have an NVIDIA GPU. CPU separation is significantly slower.
- **Memory (VRAM)**: Some larger models require at least 6GB-8GB of VRAM.
- **Denoising**: Use denoising options if the original audio is low quality.

## 📁 Output
Separated stems are saved in the `output/` directory of your project folder.
- `*_Vocals.wav`: The extracted vocal track.
- `*_Instrumental.wav`: The backing track for your karaoke video.
