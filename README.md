# Anima Image Generation Workflows

![The Pose + Auto-tag workflow in ComfyUI: pose from image 1, look from image 2, finished image on the right](workflows/screenshot-pose-autotag.webp)

Image generation workflows for the [Anima](https://huggingface.co/circlestone-labs/Anima) image model displayed via ComfyUI, set up on a Mac (Apple Silicon, M4, 24 GB). Every workflow uses **Anima Base + the Turbo LoRA**.

| Workflow | What it does |
|---|---|
| `Anima - Pose + Auto-tag.json` | Main Workflow: Allows you to generate a character in any pose you want: pose from image 1, and characteristics from image 2 are combined with your own prompt into a final prompt (can be edited with a switch): final prompt + pose = generated image!|
| `Anima Turbo.json` | Generates an image based on text |
| `Anima Turbo - Image to Image.json` | Generates an image based on the sample image you give it|
| `Anima Turbo - Batch Image to Image.json` | Multiple image input, for every image in `ComfyUI/input/img2img_batch/` |
| `Anima - Pose + Character.json` | Copies the pose from an image (SDPose, then Anima LLLite pose control); you describe the character in the prompt |

## Setup

1. Install [ComfyUI](https://github.com/comfyanonymous/ComfyUI) (tested with 0.48.0).
2. Download the models below into `ComfyUI/models/`.
3. For the Auto-tag workflow, install the WD14 Tagger custom node:
   ```bash
   cd ComfyUI/custom_nodes
   git clone https://github.com/pythongosssss/ComfyUI-WD14-Tagger.git
   ../.venv/bin/pip install -r ComfyUI-WD14-Tagger/requirements.txt
   ```
   The tagger model (`wd-swinv2-tagger-v3`) downloads itself the first time it runs.
4. Copy `workflows/*.json` to `ComfyUI/user/default/workflows/` and `example-inputs/*.png` to `ComfyUI/input/`.
5. Start ComfyUI and open a workflow from the Workflows sidebar.

(If too annoying to set up just have an LLM read this readme :)

### Models

| File | Folder in `ComfyUI/models/` | Download |
|---|---|---|
| `anima-base-v1.0.safetensors` (3.9 GB) | `diffusion_models/` | [link](https://huggingface.co/circlestone-labs/Anima/resolve/main/split_files/diffusion_models/anima-base-v1.0.safetensors) |
| `anima-turbo-lora-v0.2.safetensors` (142 MB) | `loras/` | [link](https://huggingface.co/circlestone-labs/Anima-Official-LoRAs/resolve/main/anima-turbo-lora-v0.2.safetensors) |
| `qwen_3_06b_base.safetensors` | `text_encoders/` | [link](https://huggingface.co/circlestone-labs/Anima/resolve/main/split_files/text_encoders/qwen_3_06b_base.safetensors) |
| `qwen_image_vae.safetensors` | `vae/` | [link](https://huggingface.co/circlestone-labs/Anima/resolve/main/split_files/vae/qwen_image_vae.safetensors) |
| `anima-lllite-pose-1.safetensors` (22 MB), pose workflows only | `model_patches/` | [Comfy-Org/Anima-LLLite](https://huggingface.co/Comfy-Org/Anima-LLLite) |
| `sdpose_wholebody_fp16.safetensors`, pose workflows only | `checkpoints/` | [link](https://huggingface.co/Comfy-Org/SDPose/resolve/main/checkpoints/sdpose_wholebody_fp16.safetensors) |

Each model has its own license; see its Hugging Face page (Anima: [LICENSE.md](https://huggingface.co/circlestone-labs/Anima/blob/main/LICENSE.md)).

### Quick Start shortcut (macOS, zsh)

Add this to `~/.zshrc`, then whenever you type `comfy` in a new terminal tab it'll automatically start up ComfyUI and open it in the browser:

```bash
alias comfy="cd ~/ComfyUI && .venv/bin/python main.py --auto-launch"
```

## Tips

- **Pose control only works when the prompt also describes the pose** (e.g. "standing on one leg, arms stretched out"). The Auto-tag workflow does this for you by keeping the pose tags it finds in image 1.
- **Edit the final prompt (Auto-tag):** run once, copy the text from *Final prompt*, paste it into *Your edited prompt*, change it, turn on *Use my edited prompt?*, and run again. To see the prompt without making an image, select the *Final prompt* node and use the play button ("Execute to selected output nodes").

`example-inputs/` holds AI-generated test images, so every workflow runs right away.
