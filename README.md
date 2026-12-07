# 🖤 FLUX.2 Klein 9B Workflow: Advanced (LoRA, Text to Image, Reference, Hires fix, Inpaint, Upscale)

The essentials, easy to navigate, few custom nodes. A ComfyUI workflow for FLUX.2 Klein 9B with text to image, reference edit, hires fix, inpaint, and a 2x detail upscale with a before/after slider, in one graph.

by BloodRaiNxp

![Workflow overview](images/preview_Klein_xp_advanced_large.png)

Closer look at the READ FIRST and QUICK TEST notes:

![READ FIRST](images/preview_Klein_xp_advanced_readme.png)

🔗 𝗔𝗹𝘀𝗼 𝗮𝘃𝗮𝗶𝗹𝗮𝗯𝗹𝗲

- Simple beginner workflow (core nodes only): [FLUX.2 Klein 9B workflow](https://github.com/BloodRaiNxp/flux2-klein-comfyui-workflow) ([Civitai](https://civitai.com/models/3072136))
- 𝗞𝗹𝗲𝗶𝗻_𝘅𝗽 𝗙𝗶𝗻𝗶𝘀𝗵𝗲𝗿 — finish a picture you already have, including ones made with other models or tools. [klein-xp-finisher-comfyui-workflow](https://github.com/BloodRaiNxp/klein-xp-finisher-comfyui-workflow) ([Civitai](https://civitai.com/models/3076687))

## 📦 What's inside

Eight numbered sections. A switch panel turns sections 3–8 on or off. Only Text to Image is on at the start. One prompt feeds every section. Size cheat sheet built in. Starter prompts and a built-in QUICK TEST note are in the graph.

1. Models + 3 LoRA slots
2. Prompt
3. Text to Image
4. Reference edit
5. Hires fix 1.5x
6. Your own picture
7. Inpaint with soft paste-back
8. Detail upscale 2x + before/after compare

## ⚙️ Requirements

Use a recent ComfyUI build with FLUX.2 nodes, plus two custom node packs (install with ComfyUI Manager, then restart):

- [rgthree-comfy](https://github.com/rgthree/rgthree-comfy) (Switches panel, Any Switch, Before/After)
- [ComfyUI_UltimateSDUpscale](https://github.com/ssitu/ComfyUI_UltimateSDUpscale) (Detail upscale)

Everything else is core ComfyUI.

**Turn off Nodes 2.0** in ComfyUI Settings (search "Nodes 2.0") before you use this workflow. With it on, the Switches panel and the Before / After box don't draw correctly (thin strip, no numbers, switches out of sync).

### 📥 Models

#### 𝗟𝗶𝗴𝗵𝘁, 𝟭𝟮 𝗚𝗕 𝗰𝗮𝗿𝗱𝘀 (𝗱𝗲𝗳𝗮𝘂𝗹𝘁)

| Role | Filename | Folder | Download |
| --- | --- | --- | --- |
| Diffusion model | `flux-2-klein-base-9b-fp8.safetensors` (9.6 GB) | `models/diffusion_models` | [Hugging Face](https://huggingface.co/black-forest-labs/FLUX.2-klein-base-9b-fp8/resolve/main/flux-2-klein-base-9b-fp8.safetensors) |
| Text encoder | `qwen_3_8b_fp8mixed.safetensors` (8.7 GB) | `models/text_encoders` | [Hugging Face](https://huggingface.co/Comfy-Org/Flux-2-Klein-9B/resolve/main/split_files/text_encoders/qwen_3_8b_fp8mixed.safetensors) |
| VAE | `flux2-vae.safetensors` (0.3 GB) | `models/vae` | [Hugging Face](https://huggingface.co/Comfy-Org/Flux-2-Klein-9B/resolve/main/split_files/vae/flux2-vae.safetensors) |
| Upscale model | `4x-UltraSharp.pth` (67 MB) | `models/upscale_models` | [Hugging Face](https://huggingface.co/Kim2091/UltraSharp/resolve/main/4x-UltraSharp.pth) |
| LoRAs (optional) | your files | `models/loras` | your own files |

The diffusion model is on the Black Forest Labs page: log in to Hugging Face and accept the licence first. Klein 9B is non-commercial, read it before any commercial use.

ComfyUI moves the text encoder to system RAM when it needs room, so 32 GB of RAM helps. Keep 1024 px pictures, Hires fix 1.5x, and upscale tiles at 1024.

#### 𝗛𝗲𝗮𝘃𝘆, 𝟮𝟰 𝗚𝗕 𝗰𝗮𝗿𝗱𝘀

Pick these in the loaders instead. The same LoRAs work on both. You can also use the larger sizes and Hires fix 2.0.

| Role | Filename | Folder | Download |
| --- | --- | --- | --- |
| Diffusion model | `flux-2-klein-base-9b.safetensors` (18.2 GB) | `models/diffusion_models` | [Hugging Face](https://huggingface.co/black-forest-labs/FLUX.2-klein-base-9B/resolve/main/flux-2-klein-base-9b.safetensors) |
| Text encoder | `qwen_3_8b.safetensors` (16.4 GB) | `models/text_encoders` | [Hugging Face](https://huggingface.co/Comfy-Org/Flux-2-Klein-9B/resolve/main/split_files/text_encoders/qwen_3_8b.safetensors) |

In **Load Qwen3 8B**, the type must stay `flux2`.

## 🚀 How to load

1. Turn off Nodes 2.0 (see above).
2. Install the two custom node packs with ComfyUI Manager, then restart.
3. Download the files and check the loaders in **1 · Models**.
4. Open ComfyUI and drag `Klein_xp_advanced.json` onto the canvas, or use **Load**.
5. Type a prompt (a sample is in the box) and press Ctrl+Enter.
6. Turn other sections on in the Switches panel. Only Text to Image is on at the start.
7. To check every section, follow the QUICK TEST note under READ FIRST.

### 🔘 Bypass vs mute

- Bypass a node with **Ctrl+B** (it turns purple).
- Do not use **Ctrl+M** (mute). Muting gives a "Missing connection" error.
- Turn a LoRA slot on only after you pick a real file in it.
- If you don't have rgthree: right-click a group title and choose **Set Group Nodes to Always** (on) or **Bypass Group Nodes** (off). Never choose **Set Group Nodes to Never**.

### 🖌️ Inpaint tips

- Right-click the picture > Open in MaskEditor. Set brush Opacity to 1 and Hardness to 1, then paint and Save. A faint mask barely changes the spot.
- Denoise starts at 0.6 for faces, lips, and hands. Adding something new? Raise it to 0.9–1.0 and draw a bigger mask.
- Use the picture's original prompt and only change the part you are fixing.
- If the fixed spot looks too smooth or too glossy, try CFG 4. The default stays at 5.
- If the picture was made with a different model (or no LoRA), load the LoRA you made it with and describe the texture in the prompt (for example matte, grainy, brush texture). A quick touch-up in a photo editor is normal too.

## ⏱️ Rough timings

Measured on a 12 GB card. Your times will vary with hardware, size, and settings.

| Step | Rough time |
| --- | --- |
| Text to image | about 20 seconds |
| Hires fix 1.5x | about 40 seconds total |
| Detail upscale, 1024 input (2048 out) | about 1.5 minutes (longer with seam fix on) |
| Detail upscale, 2048 input (4096 out) | several minutes |
| Inpaint | about 10–15 seconds |

## 📁 Files

- `Klein_xp_advanced.json` — the workflow
- `LICENSE` — CC BY 4.0 license

## 📜 License

This workflow is released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You're free to use and share it, including commercially, as long as you credit **BloodRaiNxp** ([@BloodRaiNxp on X](https://x.com/BloodRaiNxp)).