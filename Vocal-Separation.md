# Vocal Separation (UVR)

NC-KTV integrates **Audio-Separator** to provide state-of-the-art vocal separation using UVR (Ultimate Vocal Remover) models.
On MSVC builds, this is done via hardware-accelerated C++ ONNX inference. On MinGW builds, a lightning-fast Python subprocess bridge is utilized instead to handle `ai.onnx` operations safely.

##  Supported Models

The application supports various models optimized for different use cases:
- **VR Architecture**: Best for older recordings or specific stems.
- **MDX-Net**: High-performance models (e.g., Kim_Vocal_2, MDX-V5).
- **Demucs**: Great for full stem separation (Drums, Bass, Other, Vocals).

---

##  Model Comparison: Speed vs Quality

### **KARA_2** (MDX-Net Architecture)
- **Architecture**: MDX-Net (Music Demixing Challenge Network)
- **Quality**: ⭐⭐⭐⭐⭐ Excellent - Best for karaoke
- **Speed**: Slower (30-60s for 3-4 min song on GPU)
- **Why slower**: More complex neural network, higher-resolution processing, millions of parameters
- **Best for**: Final karaoke videos, songs with complex vocals/harmonies
- **File**: `UVR_MDXNET_KARA_2.onnx`

### **6_HP-Karaoke** (VR Architecture)
- **Architecture**: VR (Vocal Remover) - U-Net based
- **Quality**: ⭐⭐⭐⭐ Very Good
- **Speed**: Fast (10-20s for 3-4 min song on GPU)
- **Why faster**: Lighter network, fewer parameters, optimized processing
- **Best for**: Quick processing, testing, clear vocals
- **File**: `6_HP-Karaoke-UVR.pth`

### **5_HP-Karaoke** (VR Architecture) 
- **Architecture**: VR (Vocal Remover)
- **Quality**: ⭐⭐⭐⭐ Very Good
- **Speed**: Fast (10-20s for 3-4 min song on GPU)
- **Best for**: Alternative to 6_HP if quality differs
- **File**: `5_HP-Karaoke-UVR.pth`

---

##  Processing Time Comparison (3-4 min song)

| Model | Architecture | GPU Time | CPU Time | Quality | Recommended Use |
|-------|--------------|----------|----------|---------|-----------------|
| **KARA_2** | MDX-Net | 30-60s | 5-10 min | ⭐⭐⭐⭐⭐ | Final videos |
| **6_HP-Karaoke** | VR | 10-20s | 2-3 min | ⭐⭐⭐⭐ | Quick drafts |
| **4_HP-UVR** | VR | 15-25s | 2-4 min | ⭐⭐⭐ | Testing |

---

##  Recommendations

**Use KARA_2 when**:
- Creating final karaoke videos for sharing
- Song has lots of reverb, harmonies, or background vocals
- Quality is more important than speed
- You're willing to wait for best results

**Use 6_HP-Karaoke when**:
- Need quick results for previewing
- Song already has clear, separated vocals
- Batch processing multiple songs
- Testing timing/lyrics before final render

**Speed optimization tips**:
1. **GPU Acceleration**: Always use CUDA (NVIDIA GPU) - 5-10x faster than CPU
2. **Process overnight**: Batch multiple songs for final quality
3. **Quick draft workflow**: Use fast models for editing, KARA_2 for export
4. **VRAM**: Ensure 6-8GB+ VRAM for large models

##  Performance Tips

- **GPU Acceleration**: Always use CUDA if you have an NVIDIA GPU. CPU separation is significantly slower.
  - On MinGW builds utilizing the Python bridge, PyTorch automatically selects CUDA if the embedded Python environment supports it.
- **Memory (VRAM)**: Some larger models require at least 6GB-8GB of VRAM.
- **Denoising**: Use denoising options if the original audio is low quality.

##  Output
Separated stems are saved in the `output/` directory of your project folder.
- `*_Vocals.wav`: The extracted vocal track.
- `*_Instrumental.wav`: The backing track for your karaoke video.

