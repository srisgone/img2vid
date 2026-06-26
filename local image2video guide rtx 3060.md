# Complete Local Image-to-Video Setup Guide
## RTX 3060 12GB · ComfyUI 0.25.x · Windows Portable Build

*Last updated: June 2026 · All downloads from Hugging Face only (no Civitai)*

---

## 1. Recommended Primary Model

### Winner: **Wan 2.2 14B I2V — GGUF Q4_K_M quantization**

This is the community consensus pick for 12GB cards and the strongest starting point for your hardware.

**Why Wan 2.2 14B GGUF over the alternatives:**

**Wan 2.2 14B GGUF (recommended)**
- Quality: The best open-source I2V model available. Uses a Mixture-of-Experts architecture (two 14B expert models — high-noise for layout, low-noise for detail — totalling 27B params but only 14B active per step). Cinematic motion coherence, strong prompt adherence, excellent human motion.
- VRAM: Q4_K_M quant is 9.65 GB on disk; peaks at ~6–8 GB VRAM at 480p with T5 text encoder offloaded to CPU RAM. Fits your 12 GB card comfortably.
- Speed: ~15 minutes per 81-frame (≈5 sec) 480p clip on RTX 3060 at 20 steps. With LightX2V speed LoRA at 4 steps: ~4–5 minutes.
- Ecosystem: Largest LoRA library (LightX2V Lightning, CausVid, motion LoRAs). Fun InP (first/last frame), Fun Control (pose/depth/canny), Animate (character animation) variants all available.

**Wan 2.2 TI2V-5B (alternative if you want speed)**
- Simpler single model (no MoE high/low noise routing). Faster, ~8 GB VRAM at FP16.
- Quality is noticeably below the 14B. Struggles with complex motion and fine detail.
- Good for quick previews, but the 14B GGUF Q4_K_M actually produces better results despite the quantization.

**HunyuanVideo 1.5**
- Strong quality, good motion. But much hungrier on VRAM — the 13B base model needs aggressive quantization for 12GB, and community ComfyUI integration is less mature than Wan.
- One user on a 3060 12GB + 16GB RAM reported it would not run; Wan I2V worked.

**LTX-Video 2 (19B)**
- Generates video + audio simultaneously, which is impressive. But 19B params means even GGUF Q4 is tight on 12GB.
- Newer, fewer community workflows and LoRAs. Requires a manual patch to the ComfyUI-GGUF node.
- Better suited to 16GB+ cards.

**Bottom line:** Start with Wan 2.2 14B I2V GGUF Q4_K_M. It is the tested, proven path for RTX 3060 12GB with the most documentation, workflows, and community support.

---

## 2. Complete Installation & Setup

All paths below assume your base is:
```
C:\AI\ComfyUI_windows_portable\
```

### 2A. Update ComfyUI

Your build is from June 18, 2026, which should be recent enough. But verify:

**Method 1 — Built-in updater:**
Double-click:
```
C:\AI\ComfyUI_windows_portable\update\update_comfyui.bat
```

**Method 2 — Via the UI:**
Launch ComfyUI → click **Manager** (top-right) → **Update ComfyUI** → restart.

### 2B. Install Required Custom Nodes

Open a **CMD prompt** inside `C:\AI\ComfyUI_windows_portable\` and run:

```cmd
:: CRITICAL — GGUF model loading support
git clone https://github.com/city96/ComfyUI-GGUF ComfyUI\custom_nodes\ComfyUI-GGUF
.\python_embeded\python.exe -s -m pip install -r ComfyUI\custom_nodes\ComfyUI-GGUF\requirements.txt

:: Video output encoding (MP4/GIF export)
git clone https://github.com/Kosinkadink/ComfyUI-VideoHelperSuite ComfyUI\custom_nodes\ComfyUI-VideoHelperSuite
.\python_embeded\python.exe -s -m pip install -r ComfyUI\custom_nodes\ComfyUI-VideoHelperSuite\requirements.txt

:: Kijai's WanVideo wrapper (advanced MoE routing, ControlNet, FaceID)
git clone https://github.com/kijai/ComfyUI-WanVideoWrapper ComfyUI\custom_nodes\ComfyUI-WanVideoWrapper
.\python_embeded\python.exe -s -m pip install -r ComfyUI\custom_nodes\ComfyUI-WanVideoWrapper\requirements.txt

:: Utility nodes (optional but recommended)
git clone https://github.com/kijai/ComfyUI-KJNodes ComfyUI\custom_nodes\ComfyUI-KJNodes
.\python_embeded\python.exe -s -m pip install -r ComfyUI\custom_nodes\ComfyUI-KJNodes\requirements.txt

:: ComfyUI Manager (if not already installed — lets you auto-install missing nodes)
git clone https://github.com/ltdrdata/ComfyUI-Manager ComfyUI\custom_nodes\ComfyUI-Manager
```

If any `requirements.txt` doesn't exist for a node, that's fine — it means no extra pip packages are needed.

**After cloning, restart ComfyUI.**

### 2C. Model Files to Download

Below is every file you need, the Hugging Face source, and where to put it.

#### Diffusion Model (the main I2V model — GGUF quantized)

| File | Source | Size | Place in |
|------|--------|------|----------|
| `wan2.2-i2v-a14b-highnoise-Q4_K_M.gguf` | [QuantStack/Wan2.2-I2V-A14B-GGUF](https://huggingface.co/QuantStack/Wan2.2-I2V-A14B-GGUF) | ~9.65 GB | `ComfyUI\models\unet\` |

**Important note about Wan 2.2 MoE:** The GGUF I2V model from QuantStack packages both the high-noise and low-noise experts into a single GGUF file (the filename says "highnoise" but the MoE routing is handled internally by the GGUF loader). If your workflow or node requires separate high/low noise models (e.g., the official ComfyUI template), you may instead need the FP8 safetensors versions — see the fallback option below.

**Fallback — FP8 safetensors (if using official ComfyUI MoE workflow templates):**

| File | Source | Size | Place in |
|------|--------|------|----------|
| `wan2.2_i2v_high_noise_14B_fp8_scaled.safetensors` | [Comfy-Org/Wan_2.2_ComfyUI_Repackaged](https://huggingface.co/Comfy-Org/Wan_2.2_ComfyUI_Repackaged) | ~14 GB | `ComfyUI\models\diffusion_models\` |
| `wan2.2_i2v_low_noise_14B_fp8_scaled.safetensors` | Same repo | ~14 GB | `ComfyUI\models\diffusion_models\` |

*Note: The FP8 pair totals ~28 GB on disk and needs ~14 GB VRAM — this will be very tight on your 3060. The GGUF Q4_K_M path is strongly preferred for your hardware.*

#### Text Encoder

| File | Source | Size | Place in |
|------|--------|------|----------|
| `umt5_xxl_fp8_e4m3fn_scaled.safetensors` | [Comfy-Org/Wan_2.1_ComfyUI_repackaged](https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged) or [Comfy-Org/Wan_2.2_ComfyUI_Repackaged](https://huggingface.co/Comfy-Org/Wan_2.2_ComfyUI_Repackaged) | ~4.9 GB | `ComfyUI\models\text_encoders\` |

*This T5-XXL text encoder is shared across Wan 2.1 and 2.2. The FP8 version keeps it manageable. It will be offloaded to your system RAM (you need ~9 GB free RAM for T5 offload — your 24 GB system RAM is sufficient).*

#### CLIP Vision Model (required for I2V)

| File | Source | Size | Place in |
|------|--------|------|----------|
| `clip_vision_h.safetensors` | [Comfy-Org/Wan_2.1_ComfyUI_repackaged](https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged) | ~3.9 GB | `ComfyUI\models\clip_vision\` |

#### VAE

| File | Source | Size | Place in |
|------|--------|------|----------|
| `wan_2.1_vae.safetensors` | [Comfy-Org/Wan_2.1_ComfyUI_repackaged](https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged) or [Kijai/WanVideo_comfy](https://huggingface.co/Kijai/WanVideo_comfy) | ~320 MB | `ComfyUI\models\vae\` |

*Note: For the 14B I2V model, use `wan_2.1_vae.safetensors` (same VAE works for both 2.1 and 2.2 14B). The separate `wan2.2_vae.safetensors` is only needed for the 5B TI2V model.*

#### Speed LoRA (optional but highly recommended)

| File | Source | Size | Place in |
|------|--------|------|----------|
| LightX2V I2V high-noise LoRA | [lightx2v/Wan2.2-Distill-Loras](https://huggingface.co/lightx2v/Wan2.2-Distill-Loras) — look for `wan2.2_i2v_A14b_high_noise_lora_rank64_lightx2v_4step_*.safetensors` | ~500 MB | `ComfyUI\models\loras\` |
| LightX2V I2V low-noise LoRA | Same repo — `wan2.2_i2v_A14b_low_noise_lora_rank64_lightx2v_4step_*.safetensors` | ~500 MB | `ComfyUI\models\loras\` |

Alternatively, the Comfy-Org repackaged versions:

| File | Source | Place in |
|------|--------|----------|
| `wan2.2_i2v_lightx2v_4steps_lora_v1_high_noise.safetensors` | [Comfy-Org/Wan_2.2_ComfyUI_Repackaged](https://huggingface.co/Comfy-Org/Wan_2.2_ComfyUI_Repackaged) | `ComfyUI\models\loras\` |
| `wan2.2_i2v_lightx2v_4steps_lora_v1_low_noise.safetensors` | Same repo | `ComfyUI\models\loras\` |

These LoRAs cut sampling steps from 20–30 down to just 4 steps, reducing generation time by ~75%.

**Community tip:** Some users report that the older Wan 2.1 LightX2V LoRA (`lightx2v/Wan2.1-I2V-14B-480P-StepDistill-CfgDistill-Lightx2v`) actually produces better motion on Wan 2.2 base models than the official 2.2 Lightning LoRA, despite throwing console warnings about key mismatches. Worth testing both.

### 2D. Final Folder Structure

```
C:\AI\ComfyUI_windows_portable\
└── ComfyUI\
    ├── models\
    │   ├── unet\
    │   │   └── wan2.2-i2v-a14b-highnoise-Q4_K_M.gguf
    │   ├── diffusion_models\
    │   │   └── (FP8 files if using official MoE workflow)
    │   ├── text_encoders\
    │   │   └── umt5_xxl_fp8_e4m3fn_scaled.safetensors
    │   ├── clip_vision\
    │   │   └── clip_vision_h.safetensors
    │   ├── vae\
    │   │   └── wan_2.1_vae.safetensors
    │   └── loras\
    │       ├── wan2.2_i2v_lightx2v_4steps_lora_v1_high_noise.safetensors
    │       └── wan2.2_i2v_lightx2v_4steps_lora_v1_low_noise.safetensors
    └── custom_nodes\
        ├── ComfyUI-GGUF\
        ├── ComfyUI-VideoHelperSuite\
        ├── ComfyUI-WanVideoWrapper\
        ├── ComfyUI-KJNodes\
        └── ComfyUI-Manager\
```

---

## 3. Best Workflow for I2V on Your Setup

### 3A. Loading a Workflow

**Easiest method (built-in templates):**
1. Launch ComfyUI.
2. Click **Workflow** → **Browse Templates** → **Video**.
3. Select **Wan2.2 14B I2V** (or the GGUF variant if listed).
4. If nodes appear red, click **Manager** → **Install Missing Custom Nodes** → restart.

**Community GGUF workflow (recommended for 12GB):**
Search for community workflows designed for low-VRAM GGUF usage:
- The [Cordux/ComfyUI-Wan2.2-workflow](https://github.com/Cordux/ComfyUI-Wan2.2-workflow) repo on GitHub has a tested low-VRAM GGUF workflow JSON.
- Download the JSON file and drag-and-drop it onto the ComfyUI canvas.

**Manual workflow construction (GGUF path):**
The core node chain for GGUF I2V is:

```
Load Image → [your source image]
         ↓
Unet Loader (GGUF) → [wan2.2-i2v-a14b-highnoise-Q4_K_M.gguf]
         ↓
Load CLIP → [umt5_xxl_fp8_e4m3fn_scaled.safetensors]
         ↓
CLIP Text Encode → [your prompt]
         ↓
Load VAE → [wan_2.1_vae.safetensors]
         ↓
EmptyWanLatentVideo → [set width, height, length]
         ↓
KSampler → VAE Decode → VHS_VideoCombine → [output MP4]
```

For the official MoE workflow (FP8 path), you need TWO "Load Diffusion Model" nodes — one for high_noise and one for low_noise — routed through a Wan2.2 MoE switching node.

### 3B. Key Settings for RTX 3060 12GB

| Setting | Recommended Value | Notes |
|---------|------------------|-------|
| **Resolution** | 832×480, 640×480, or 480×832 (portrait) | Stick to 480p. 720p will OOM or be extremely slow. Match Wan's native aspect ratios. |
| **Frame count** | 49–81 frames | 49 frames ≈ 3 sec at 16fps. 81 frames ≈ 5 sec. Start with 49. |
| **Steps** | 20 (without LoRA) or 4 (with LightX2V LoRA) | 20 steps is the sweet spot for quality/speed. With LightX2V, 4 steps is sufficient. |
| **CFG** | 5.0–7.0 (without LoRA) or 1.0 (with LightX2V LoRA) | LightX2V distillation LoRAs are designed for CFG=1.0 with LCM sampler. |
| **Sampler** | `euler` (default) or `lcm` (with LightX2V) | Use `lcm` sampler when using the speed LoRA. |
| **Scheduler** | `normal` or `karras` | `normal` is safest. |
| **FPS** | 16 (Wan native) | Wan models are trained at 16fps. You can interpolate to 24/30fps after. |
| **Denoise** | 1.0 | For I2V, use full denoising. |

**Tested benchmark on RTX 3060 12GB:**
- 840×420 resolution, 81 frames, GGUF Q4: ~900 seconds (~15 minutes)
- 640×480, 49 frames, GGUF Q4 + LightX2V 4 steps: ~3–4 minutes

### 3C. Preparing Your Source Image

1. **Resolution:** Generate or resize your source image to match Wan's native resolutions. Good choices for 480p I2V: 832×480 (widescreen), 480×832 (portrait/vertical), 640×480, 960×960 (square). Mismatched dimensions cause errors or quality loss.

2. **Quality matters enormously.** The I2V model will preserve the look and feel of your input. Use a strong text-to-image model (Flux Dev, SDXL, or similar) to generate a detailed, well-lit, sharp starting image. Upscale if needed before feeding to I2V.

3. **Composition tips:**
   - Frame the subject with room to move — don't crop too tightly.
   - Clear, uncluttered backgrounds help the model focus on the subject's motion.
   - Good lighting and contrast. Avoid flat, overexposed images.
   - Front-facing or 3/4-angle poses give the model the best chance at consistent face animation.

### 3D. Prompting for Character Consistency + Dynamic Movement

**Structure your prompt in layers:**

```
[subject description], [action/motion], [camera movement], [environment/lighting]
```

**Examples for strong human motion:**

```
a woman with long dark hair in a red dress slowly turns toward the camera,
soft smile, hair flowing in the wind, golden hour lighting, shallow depth of field
```

```
a muscular man performing rhythmic push-ups in a gym, dramatic overhead
lighting, camera slowly pulls back, sweat glistening on skin, cinematic quality
```

**Prompting tips:**

- **Keep prompts concise and action-focused.** Wan responds well to clear, direct descriptions of motion rather than long paragraphs.
- **Use present tense, continuous actions:** "is walking," "slowly turns," "bounces rhythmically."
- **Camera direction keywords:** "static camera," "camera slowly pans left," "camera slowly zooms in," "no camera movement" (very important if you want a locked-off shot).
- **For consistency:** Describe the character's appearance in the prompt even though the image provides it. This reinforces the model's understanding.
- **Negative prompt approach:** Wan 2.2 typically doesn't use a negative prompt in the same way as SD. If your workflow has a negative prompt field, use: `blurry, distorted, deformed face, extra limbs, static, frozen`.
- **Motion strength:** Some workflows have a "motion strength" or "noise augmentation" slider. Start at 0.5–0.7. Higher values = more dramatic motion but risk face/body distortion. Lower values = subtle motion, better consistency.

---

## 4. Advanced Consistency Techniques

### 4A. First/Last Frame Control (Wan 2.2 Fun InP)

This is the single most powerful consistency technique available for your hardware. You provide both a starting image AND an ending image, and the model generates smooth interpolation between them.

**Models needed (GGUF versions for 12GB):**

| File | Source |
|------|--------|
| Wan 2.2 Fun InP (look for GGUF Q4 on HF) | Search HF for "Wan2.2-Fun-InP GGUF" or use `wan2.2_fun_inpaint_high_noise_14B_fp8_scaled.safetensors` from [Comfy-Org/Wan_2.2_ComfyUI_Repackaged](https://huggingface.co/Comfy-Org/Wan_2.2_ComfyUI_Repackaged) |

**Workflow:** ComfyUI → Workflow → Browse Templates → Video → **Wan2.2 14B Fun InP**

**How to use it:**
1. Generate your "start pose" image with your text-to-image model.
2. Generate an "end pose" image of the same character in a different position.
3. Feed both into the Fun InP workflow.
4. The model creates 3–5 seconds of smooth motion between them.

This is excellent for rhythmic or looping actions — make the last frame similar to the first frame for a seamless loop.

### 4B. ControlNet (Wan 2.2 Fun Control)

Wan 2.2 Fun Control supports pose, depth, canny edge, and trajectory control.

**For 12GB VRAM:** This is tight. The Control model is a separate checkpoint alongside the base model. Use GGUF quantized versions if available, or use the FP8 scaled versions with aggressive CPU offloading.

| File | Source |
|------|--------|
| `wan2.2_fun_control_high_noise_14B_fp8_scaled.safetensors` | [Comfy-Org/Wan_2.2_ComfyUI_Repackaged](https://huggingface.co/Comfy-Org/Wan_2.2_ComfyUI_Repackaged) |
| `wan2.2_fun_control_low_noise_14B_fp8_scaled.safetensors` | Same repo |

**Workflow:** ComfyUI → Browse Templates → Video → **Wan2.2 14B Fun Control**

**Usage for human motion:**
1. Use a ControlNet preprocessor node (like `comfyui_controlnet_aux`) to extract an OpenPose skeleton from a reference video or image sequence.
2. Feed the pose sequence + your source image to the Fun Control workflow.
3. The model follows the pose skeleton while maintaining the appearance from your source image.

*At 12GB, you may need to reduce resolution to 480×480 or 640×360 and use shorter frame counts (49 frames).*

### 4C. Wan 2.2 Animate (Character Animation)

Released September 2025, this specialized variant replicates motion from a reference video onto your character image.

**GGUF versions:** [QuantStack/Wan2.2-Animate-14B-GGUF](https://huggingface.co/QuantStack/Wan2.2-Animate-14B-GGUF) — the Q4_K_S is 10.6 GB, which should fit on 12GB VRAM.

**Usage:** Provide a source character image + a reference video showing the motion you want. The model transfers that motion to your character while preserving identity.

*This is excellent for your use case of rhythmic human movement — record or find a reference motion clip, then apply it to your generated character.*

### 4D. IP-Adapter / FaceID / Reference

For maintaining face consistency across multiple video generations:

- **IP-Adapter for Wan:** Kijai's ComfyUI-WanVideoWrapper includes IP-Adapter support. Check [Kijai/WanVideo_comfy](https://huggingface.co/Kijai/WanVideo_comfy) for compatible IP-Adapter models.
- **At 12GB:** IP-Adapter adds VRAM overhead. Use it at 480p with shorter frame counts. Expect to need aggressive offloading.
- **Simpler alternative:** Just use the same high-quality source image as the first frame for every generation. Wan I2V is quite good at preserving the input image's identity without additional adapters.

### 4E. LoRAs for Style and Motion

LoRAs go in `ComfyUI\models\loras\`. Search Hugging Face for "Wan 2.2 LoRA" — the ecosystem is large and growing.

- **Speed LoRAs:** LightX2V (already covered above). CausVid is another option for Wan 2.1 (works on 2.2 with some quality trade-off).
- **Style/motion LoRAs:** Community LoRAs for specific motion types, camera movements, or visual styles. These are model-specific (Wan 2.2 14B LoRAs won't work on the 5B model).
- **In the workflow:** Add a `LoraLoaderModelOnly` node between your model loader and the sampler.

---

## 5. Hardware Expectations & Optimizations

### 5A. Realistic Performance on RTX 3060 12GB

| Config | Resolution | Frames | Steps | Time |
|--------|-----------|--------|-------|------|
| GGUF Q4_K_M, no LoRA | 832×480 | 81 (5 sec) | 20 | ~12–15 min |
| GGUF Q4_K_M, no LoRA | 640×480 | 49 (3 sec) | 20 | ~6–8 min |
| GGUF Q4_K_M + LightX2V | 832×480 | 81 (5 sec) | 4 | ~3–5 min |
| GGUF Q4_K_M + LightX2V | 640×480 | 49 (3 sec) | 4 | ~2–3 min |
| GGUF Q4_K_M, no LoRA | 480×832 | 81 (5 sec) | 20 | ~12–15 min |

*Times are approximate. First run after loading models takes 2–3 minutes extra for initialization. Subsequent generations are faster.*

**720p is possible but painful:** Expect 30+ minutes per clip and possible OOM errors. Not recommended for iterative work. Use 480p for composition, re-run at 720p only for final output if you're willing to wait.

### 5B. Low-VRAM Tricks

1. **T5 CPU offload is automatic** in most workflows when using GGUF — the 9.4 GB T5-XXL text encoder lives in your 24 GB system RAM, not VRAM. Your 24 GB RAM is sufficient (minimum 24 GB is recommended).

2. **Close everything else.** Chrome, Discord, etc. all consume VRAM. Even your desktop compositor uses some. Close all unnecessary applications before generating.

3. **Use Tiled VAE Decode.** If VAE decoding OOMs (happens at higher resolutions), add a `VAE Decode Tiled` node instead of the standard `VAE Decode`. This processes frames in tiles, using much less VRAM.

4. **Windows virtual memory:** Ensure you have at least 32 GB of page file. The model loading process may temporarily need more RAM than physically available.
   - Settings → System → About → Advanced system settings → Performance → Settings → Advanced → Virtual memory → Change → Set to System Managed or 32768 MB minimum.

5. **`--lowvram` flag:** Launch ComfyUI with:
   ```
   .\python_embeded\python.exe -s ComfyUI\main.py --lowvram
   ```
   This enables more aggressive model offloading between CPU and GPU.

6. **Generate at 480p, upscale later.** Use a separate video upscaling model or frame-by-frame image upscaling (Real-ESRGAN, etc.) to bring 480p output to 720p or 1080p. This is much faster than generating at higher resolution.

7. **SSD storage:** Keep your models on an SSD. Model loading from HDD adds minutes to every generation.

8. **Frame interpolation for smoothness:** Generate at 16fps (Wan native), then use RIFE frame interpolation (available as a ComfyUI node) to upscale to 24fps or 30fps. This adds smoothness without additional VRAM cost during generation.

---

## 6. Common Issues & Troubleshooting

### Red/Missing Nodes After Loading Workflow
- Click **Manager** → **Install Missing Custom Nodes** → restart ComfyUI.
- If Manager isn't installed, manually clone the missing node repos into `custom_nodes\`.
- Make sure you're on the latest ComfyUI version (run `update_comfyui.bat`).

### OOM (Out of Memory) Errors
- Reduce resolution. Drop from 832×480 to 640×480 or even 512×384.
- Reduce frame count from 81 to 49.
- Ensure T5 is offloading to CPU (check console output for "offloading" messages).
- Use `--lowvram` launch flag.
- Switch to a lower GGUF quant (Q3_K_M at 7.18 GB) if Q4_K_M is too tight. Quality drop is modest.
- Use Tiled VAE Decode.

### Brown Noise / Garbage Output
- Almost always a model mismatch. Double-check you loaded the I2V model (not T2V).
- Verify your image dimensions match Wan's expected ratios.
- Confirm the correct VAE is loaded (`wan_2.1_vae.safetensors` for 14B).
- If using the MoE FP8 workflow, make sure both high_noise AND low_noise models are loaded and correctly routed.

### Frozen / No Motion
- Add explicit motion description to your prompt: "slowly walks forward," "turns head to the left."
- Add "static camera" or "no camera movement" to prevent the model from wasting its motion budget on camera panning.
- Increase motion/noise augmentation if your workflow has that slider.
- If using LightX2V LoRA and getting very little motion, try increasing the high-noise LoRA weight to 1.5 and keeping low-noise at 1.0.

### Face/Body Distortion
- Reduce motion intensity. Less dramatic movements = better consistency.
- Use lower CFG values (5.0 instead of 7.0).
- Use the First/Last Frame (Fun InP) technique to anchor both endpoints.
- Ensure your source image has a clear, well-lit face. Low-quality inputs produce distorted outputs.

### Very Slow Generation
- Confirm you're using GGUF (not FP16, which would page-thrash on 12GB).
- Use LightX2V LoRA to cut steps from 20 to 4.
- Reduce frame count and resolution.
- Check Task Manager to confirm GPU is actually being used (GPU utilization should be high). If it's at 0%, there may be a CUDA/driver issue.
- Update your NVIDIA drivers to the latest Game Ready or Studio driver.

### Extending / Longer Clips
- Wan generates a maximum of ~5 seconds per clip at 81 frames/16fps. For longer videos:
  - **Frame extension:** Use the last frame of your first clip as the input image for a second generation. Chain clips together.
  - **Fun InP chaining:** Generate clip 1 (frames A→B), then clip 2 (frames B→C), etc.
  - **LongCat model:** Built on Wan 2.2, designed for unlimited-duration video through scene-by-scene extension. Requires 16GB+ VRAM though.
  - **Post-processing:** Combine clips in a video editor (DaVinci Resolve is free). Use crossfade transitions at clip boundaries.

---

## Quick-Start Checklist

1. ☐ Update ComfyUI (`update_comfyui.bat`)
2. ☐ Clone `ComfyUI-GGUF` into `custom_nodes\` and install requirements
3. ☐ Clone `ComfyUI-VideoHelperSuite` into `custom_nodes\`
4. ☐ Clone `ComfyUI-WanVideoWrapper` into `custom_nodes\`
5. ☐ Download `wan2.2-i2v-a14b-highnoise-Q4_K_M.gguf` → `models\unet\`
6. ☐ Download `umt5_xxl_fp8_e4m3fn_scaled.safetensors` → `models\text_encoders\`
7. ☐ Download `clip_vision_h.safetensors` → `models\clip_vision\`
8. ☐ Download `wan_2.1_vae.safetensors` → `models\vae\`
9. ☐ (Optional) Download LightX2V LoRAs → `models\loras\`
10. ☐ Launch ComfyUI, load a Wan 2.2 I2V GGUF workflow
11. ☐ Upload your source image (832×480 or similar 480p)
12. ☐ Write an action-focused prompt
13. ☐ Set steps=20, CFG=5.0, frames=49
14. ☐ Click Queue Prompt. Wait ~8 minutes.
15. ☐ Iterate: adjust prompt, try LightX2V LoRA at 4 steps for faster iteration.

---

## Key Hugging Face Links (Bookmark These)

| Resource | URL |
|----------|-----|
| Wan 2.2 I2V GGUF (QuantStack) | https://huggingface.co/QuantStack/Wan2.2-I2V-A14B-GGUF |
| Wan 2.2 Official Repackaged (Comfy-Org) | https://huggingface.co/Comfy-Org/Wan_2.2_ComfyUI_Repackaged |
| Wan 2.1 Repackaged (text encoder, VAE, CLIP) | https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged |
| LightX2V Distill LoRAs | https://huggingface.co/lightx2v/Wan2.2-Distill-Loras |
| LightX2V Lightning LoRA | https://huggingface.co/lightx2v/Wan2.2-Lightning |
| Wan 2.2 Animate GGUF | https://huggingface.co/QuantStack/Wan2.2-Animate-14B-GGUF |
| City96 GGUF nodes | https://github.com/city96/ComfyUI-GGUF |
| Kijai WanVideo Wrapper | https://github.com/kijai/ComfyUI-WanVideoWrapper |
| Kijai WanVideo models | https://huggingface.co/Kijai/WanVideo_comfy |
| Wan 2.2 GitHub (official) | https://github.com/Wan-Video/Wan2.2 |
| Community low-VRAM workflow | https://github.com/Cordux/ComfyUI-Wan2.2-workflow |
