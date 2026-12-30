# AI Auto-Install & Setup Blueprint (Anima + ComfyUI Complete Pipeline)

> **Author**: `@LowAngleMuse`
> **Purpose**: This document is an automated setup blueprint designed for AI coding/desktop assistants (e.g., Antigravity, Claude Code, Cursor) capable of local file I/O and command execution.
> **Goal**: Enable a non-technical user to hand this file to an AI so the AI autonomously handles: **Hardware Inspection → Downloading Missing Tools & Models → ComfyUI + Custom Node Setup → 3-Button Toolset & Desktop Shortcuts → Automated Test Generation → (Optional) LoRA Training Setup**.

---

## 0. Core Rules for the AI (Read First)

1. **Inspect Before Installing**: Check hardware and existing software first. Report disk space and estimated download time to the user, and confirm the installation root directory (recommended: `D:\AI` or any drive with ≥ 50GB free space, referred to below as `<AI_ROOT>`).
2. **Use Plain Language**: Explain steps to the user using simple analogies (Studio = ComfyUI, Artist = Anima, Reference Notebook = LoRA, Order Sheet = CSV).
3. **Security & Privacy**: **Never hardcode API keys (such as Civitai API keys) into scripts, notes, or docs.** If the user provides one, store it strictly in the Windows User environment variable `CIVITAI_API_KEY`.
4. **Respect User Control**: Stop after installation and verification succeed. Do not silently modify config files or queue extra batches without user confirmation.
5. **Adapt to the User's Language (Auto-Localization)**: Always match the user's preferred language (e.g., Traditional Chinese, Japanese, English, etc.) for all explanations, Desktop shortcut names, output folder names, character subfolder names, CSV column headers, and output filename descriptions so the user can understand everything at a glance. *(Keep technical filenames like `.safetensors`, ComfyUI internal folders, and English prompt tags intact for system compatibility.)*

---

## Phase 1: Local Environment Inspection

Run PowerShell checks and briefly report results to the user:

- **OS**: Confirm Windows 10 / 11 (64-bit).
- **NVIDIA GPU & VRAM**: Run `nvidia-smi --query-gpu=name,memory.total --format=csv,noheader`.
  - **VRAM ≥ 12GB**: Full-speed Anima Turbo image generation + supports local Anima LoRA training.
  - **VRAM 8GB–11GB**: Full-speed Anima Turbo image generation (~6.7GB VRAM).
  - **VRAM 4GB–7GB** (e.g., RTX 3050 4GB/6GB): Supported for Anima Turbo image generation! Automatically append `--lowvram` to the ComfyUI launch command (make sure System RAM ≥ 16GB for smooth offloading). Local LoRA training is not recommended on < 12GB VRAM.
  - **VRAM < 4GB or no NVIDIA GPU**: Inform the user of insufficient hardware and stop.
- **System RAM**: ≥ 16GB recommended (≥ 32GB recommended for LoRA training).
- **Disk Space**: Identify a drive with ≥ 50GB free space for `<AI_ROOT>`.
- **Existing Tools**: Check `python --version`, `git --version`, and `7z`. Install missing Python 3.10–3.12 or Git via `winget` or guide the user.

---

## Phase 2: Install ComfyUI Portable & Anima Core Models

### 2.1 Download & Extract ComfyUI Windows Portable
1. Download the latest `ComfyUI_windows_portable_nvidia.7z` from official GitHub Releases (`comfyanonymous/ComfyUI`).
2. Extract to `<AI_ROOT>\ComfyUI\ComfyUI_windows_portable\`.
3. Launch command (append `--lowvram` if GPU VRAM is 4GB–7GB):
   ```powershell
   <AI_ROOT>\ComfyUI\ComfyUI_windows_portable\python_embeded\python.exe <AI_ROOT>\ComfyUI\ComfyUI_windows_portable\ComfyUI\main.py --windows-standalone-build --port 8188
   ```

### 2.2 Download Anima Core Models (Cosmos-Predict2-2B Architecture)
Download from CircleStone Labs / Comfy Org official Hugging Face repositories into `<AI_ROOT>\ComfyUI\ComfyUI_windows_portable\ComfyUI\models\`:

| Role | Relative Path under `ComfyUI\models\` | Notes |
| :--- | :--- | :--- |
| **Generation Model** | `diffusion_models\anima-turbo-v1.2.safetensors` | 8-step fast generation (primary) |
| **Training Base** (Optional) | `diffusion_models\anima-base-v1.0.safetensors` | Only needed for LoRA training |
| **Text Encoder** | `text_encoders\qwen_3_06b_base.safetensors` | Qwen 3 0.6B (tags + natural language) |
| **VAE** | `vae\qwen_image_vae.safetensors` | Image decoder |

### 2.3 Install Custom JPG Save Node (`SaveImageJPG`)
Default PNG files are huge. Create `<AI_ROOT>\ComfyUI\ComfyUI_windows_portable\ComfyUI\custom_nodes\save_jpg\__init__.py` (quality 92, supports Unicode filenames and automatic subfolders):

```python
import os
import numpy as np
from PIL import Image
import folder_paths


class SaveImageJPG:
    def __init__(self):
        self.output_dir = folder_paths.get_output_directory()
        self.type = "output"

    @classmethod
    def INPUT_TYPES(cls):
        return {
            "required": {
                "images": ("IMAGE",),
                "filename_prefix": ("STRING", {"default": "anima_output"}),
                "quality": ("INT", {"default": 92, "min": 50, "max": 100}),
            }
        }

    RETURN_TYPES = ()
    FUNCTION = "save"
    OUTPUT_NODE = True
    CATEGORY = "image"

    def save(self, images, filename_prefix="anima_output", quality=92):
        full, name, counter, subfolder, _ = folder_paths.get_save_image_path(
            filename_prefix, self.output_dir, images[0].shape[1], images[0].shape[0]
        )
        results = []
        for image in images:
            arr = (255.0 * image.cpu().numpy()).clip(0, 255).astype(np.uint8)
            img = Image.fromarray(arr)
            file = f"{name}_{counter:05}_.jpg"
            img.save(os.path.join(full, file), quality=int(quality))
            results.append({"filename": file, "subfolder": subfolder, "type": self.type})
            counter += 1
        return {"ui": {"images": results}}


NODE_CLASS_MAPPINGS = {"SaveImageJPG": SaveImageJPG}
NODE_DISPLAY_NAME_MAPPINGS = {"SaveImageJPG": "Save Image JPG"}
```

---

## Phase 3: Build the 3-Button Toolset & Auto-Sorting Output

Create the 3 scripts and `.bat` launchers in `<AI_ROOT>\anima_tools\`, and place shortcuts inside a Desktop folder named `AI-ANIMA` (`1.Start_Anima`, `2.Stop_Anima`, `3.Anima_Batch_Draw`, `Output_Images`, `LoRA_Notebooks`, `CSV_Orders` — **localize these shortcut names, subfolder names, CSV headers, and output filename descriptions into the user's preferred language**; UTF-8 is fully supported):

### 3.1 Output Folder Structure (Auto-Created)
```text
ComfyUI\output\
├── SFW\              (General images, sorted by character subfolder)
├── NSFW\             (Adult/suggestive images, sorted by character subfolder)
├── Test_Images\      (LoRA weight & parameter tests)
└── Logs_and_Docs\
    └── generation_log.csv  (Auto-records timestamp, folder, filename, seed, and full prompt)
```

### 3.2 Tool 1: `start_anima.py` (`1.Start_Anima.bat`)
- Checks if another GPU image server (e.g., Port 7860) is running to prevent VRAM conflicts.
- Starts ComfyUI on Port 8188 and opens `http://127.0.0.1:8188` once ready.

### 3.3 Tool 2: `stop_anima.py` (`2.Stop_Anima.bat`)
- Safely terminates the ComfyUI process on Port 8188 to free GPU VRAM immediately.

### 3.4 Tool 3: `anima_batch.py` (`3.Anima_Batch_Draw.bat`)
Supports drag-and-drop of UTF-8-SIG CSV files with columns:
`id,character,rating,prompt,aspect,lora,seed`

Template (replace `<AI_ROOT>` with the actual path):

```python
import csv, datetime, json, pathlib, random, re, sys, time, urllib.request

__blueprint_author__ = "@LowAngleMuse"
API = "http://127.0.0.1:8188"
OUTPUT_DIR = pathlib.Path(r"<AI_ROOT>\ComfyUI\ComfyUI_windows_portable\ComfyUI\output")
LOG_DIR = OUTPUT_DIR / "Logs_and_Docs"
LOG_CSV = LOG_DIR / "generation_log.csv"

# Character template: ("FolderName", "trigger_word", "lora_file_or_None", "base_appearance", "char_negative_prompt")
CHARS = {
    "char_a": ("CharacterA", "", None, "1girl, solo, adult woman", ""),
    "none": ("General", "", None, "1girl, solo, adult woman", ""),
}

# Always-on base LoRAs (optional, e.g., skin texture or dynamic pose)
# Format: ("filename.safetensors", weight)
DEFAULT_LORAS = [
    # ("real_skin.safetensors", 0.6),
    # ("dynamic_pose_anima.safetensors", 1.0),
]

# Optional per-row LoRA alias map (CSV 'lora' column format: "alias:weight;alias2:weight")
LORA_MAP = {}

SIZES = {
    "portrait": (832, 1216),
    "landscape": (1216, 832),
    "9:16": (768, 1344),
    "square": (1024, 1024),
}


def safe_name(s):
    s = re.sub(r'[\\/:*?"<>|]+', "_", s).strip(" _.")
    return s[:40] if len(s) > 40 else s


def get_rating_folder(rating):
    r = rating.strip().lower()
    if r in ("sensitive", "nsfw", "explicit", "questionable", "r18", "18+"):
        return "NSFW"
    return "SFW"


def post(p, d):
    req = urllib.request.Request(
        API + p, data=json.dumps(d).encode("utf-8"), headers={"Content-Type": "application/json"}
    )
    return json.loads(urllib.request.urlopen(req, timeout=30).read())


def get(p):
    return json.loads(urllib.request.urlopen(API + p, timeout=30).read())


def log_row(filename, folder, char_name, rating, size, seed, desc, full_prompt):
    LOG_DIR.mkdir(parents=True, exist_ok=True)
    new_file = not LOG_CSV.exists()
    with open(LOG_CSV, "a", encoding="utf-8-sig", newline="") as f:
        w = csv.writer(f)
        if new_file:
            w.writerow(["Timestamp", "Folder", "FilenamePrefix", "Character", "Rating", "Aspect", "Seed", "ID/Desc", "FullPrompt"])
        w.writerow([datetime.datetime.now().strftime("%Y-%m-%d %H:%M:%S"), folder, filename, char_name, rating, size, seed, desc, full_prompt])


def workflow(prompt, lora, seed, w, h, name, extra_loras=None, neg_extra=""):
    neg_text = "worst quality, low quality, bad anatomy, bad hands, extra fingers, watermark"
    if neg_extra:
        neg_text = f"{neg_text}, {neg_extra}"
    nodes = {
        "1": {"class_type": "UNETLoader", "inputs": {"unet_name": "anima-turbo-v1.2.safetensors", "weight_dtype": "default"}},
        "3": {"class_type": "CLIPLoader", "inputs": {"clip_name": "qwen_3_06b_base.safetensors", "type": "stable_diffusion"}},
        "4": {"class_type": "VAELoader", "inputs": {"vae_name": "qwen_image_vae.safetensors"}},
        "5": {"class_type": "CLIPTextEncode", "inputs": {"text": prompt, "clip": ["3", 0]}},
        "6": {"class_type": "CLIPTextEncode", "inputs": {"text": neg_text, "clip": ["3", 0]}},
        "7": {"class_type": "EmptyLatentImage", "inputs": {"width": w, "height": h, "batch_size": 1}},
        "8": {"class_type": "VAEDecode", "inputs": {"samples": ["2", 0], "vae": ["4", 0]}},
        "9": {"class_type": "SaveImageJPG", "inputs": {"images": ["8", 0], "filename_prefix": name, "quality": 92}},
    }
    model = ["1", 0]
    if lora:
        nodes["10"] = {"class_type": "LoraLoaderModelOnly", "inputs": {"model": model, "lora_name": lora, "strength_model": 0.9}}
        model = ["10", 0]

    extra_list = extra_loras or []
    extra_names = {lf for lf, _ in extra_list}
    node_id = 15
    for lf, strength in DEFAULT_LORAS:
        if lf not in extra_names:
            nodes[str(node_id)] = {"class_type": "LoraLoaderModelOnly", "inputs": {"model": model, "lora_name": lf, "strength_model": strength}}
            model = [str(node_id), 0]
            node_id += 1
    for lf, strength in extra_list:
        nodes[str(node_id)] = {"class_type": "LoraLoaderModelOnly", "inputs": {"model": model, "lora_name": lf, "strength_model": strength}}
        model = [str(node_id), 0]
        node_id += 1

    nodes["2"] = {
        "class_type": "KSampler",
        "inputs": {
            "model": model, "positive": ["5", 0], "negative": ["6", 0], "latent_image": ["7", 0],
            "seed": seed, "steps": 8, "cfg": 1.0, "sampler_name": "euler", "scheduler": "simple", "denoise": 1.0,
        },
    }
    return nodes


def main():
    if len(sys.argv) < 2:
        print("Drag and drop a CSV file onto this script, or enter its path:")
        path = input("CSV path: ").strip('"')
    else:
        path = sys.argv[1]
    rows = list(csv.DictReader(open(path, encoding="utf-8-sig")))
    today = datetime.datetime.now().strftime("%Y%m%d")
    print(f"Starting batch generation for {len(rows)} image(s)...")
    for i, row in enumerate(rows, 1):
        desc = (row.get("id") or f"art_{i:02d}").strip()
        char = (row.get("character") or "none").strip().lower()
        rating = (row.get("rating") or "safe").strip()
        prompt = (row.get("prompt") or "").strip()
        size = (row.get("aspect") or "portrait").strip().lower()
        extra_loras = []
        for part in (row.get("lora") or "").split(";"):
            part = part.strip()
            if not part:
                continue
            if ":" in part:
                lname, lstr = part.rsplit(":", 1)
                try:
                    strength = float(lstr)
                except ValueError:
                    lname, strength = part, 0.8
            else:
                lname, strength = part, 0.8
            lfile = LORA_MAP.get(lname.strip(), lname.strip())
            if not lfile.endswith(".safetensors"):
                lfile += ".safetensors"
            extra_loras.append((lfile, strength))
        seed = row.get("seed") or ""
        seed = int(seed) if str(seed).strip().isdigit() else random.randint(1, 999999999)
        char_name, trigger, lora, base, neg_extra = CHARS.get(char, CHARS["none"])
        rating_folder = get_rating_folder(rating)
        subfolder = f"{rating_folder}/{char_name}"
        full = ", ".join(x for x in [rating, trigger, base, prompt] if x)
        w, h = SIZES.get(size, (832, 1216))
        prefix_only = f"{today}_{char_name}_{safe_name(desc)}"
        prefix = f"{subfolder}/{prefix_only}"
        pid = post("/prompt", {"prompt": workflow(full, lora, seed, w, h, prefix, extra_loras, neg_extra)})["prompt_id"]
        print(f"[{i}/{len(rows)}] Generating {prefix}...")
        while True:
            hist = get(f"/history/{pid}")
            if pid in hist:
                break
            time.sleep(2)
        log_row(prefix_only, subfolder, char_name, rating, size, seed, desc, full)
        print(f"[{i}/{len(rows)}] Done: {prefix}")
    print(f"All done! Images sorted into output folders; log saved to {LOG_CSV.name}")
    input("Press Enter to close")


if __name__ == "__main__":
    main()
```

---

## Phase 4: Automated Verification Test

After setup, the AI must verify everything end-to-end:
1. Start ComfyUI (Port 8188) and wait for `/system_stats` to return HTTP 200.
2. Generate 1 test image into `Test_Images/` via the API or a 1-row CSV.
3. Verify a `.jpg` file (> 50KB) exists in `ComfyUI\output\Test_Images\` and a row was logged in `generation_log.csv`.
4. Report completion and the output path to the user.

---

## Phase 5: Anima LoRA Training Setup (Optional, Requires VRAM ≥ 12GB)

When the user wants to train custom character LoRAs, follow these **mandatory pitfall preventions**:

1. **Tool**: `kohya-ss/sd-scripts` inside an isolated venv at `<AI_ROOT>\sd-scripts`.
2. **Critical Pitfall Checklist**:
   - **Windows Encoding Crash**: Always set `PYTHONUTF8=1` before running training scripts.
   - **CPU PyTorch Overwrite**: Installing `diffusers` often pulls CPU-only torch; explicitly reinstall CUDA torch (e.g., `torch 2.7.1+cu128`).
   - **Broken Editable Requirement**: If `requirements.txt` contains an invalid `-e .` line, install packages manually.
   - **Text Encoder Cache Conflict**: When using `--cache_text_encoder_outputs`, set **`shuffle_caption = false`** in the dataset config and pass **`--network_train_unet_only`**.
   - **VRAM Conflict**: Always close ComfyUI before training.
3. **Proven Training Command Core** (verified on RTX 3060 12GB):
   - Base model: `anima-base-v1.0.safetensors` (**do NOT train on Turbo**)
   - Resolution: `1024`, buckets `512–1024`, batch size `1`, caption extension `.txt`
   - Core flags:
     ```text
     anima_train_network.py --network_module networks.lora_anima --network_dim 32 --network_alpha 32 --learning_rate 1e-4 --unet_lr 1e-4 --text_encoder_lr 1e-5 --mixed_precision bf16 --cache_latents --cache_text_encoder_outputs --gradient_checkpointing --optimizer_type adamw8bit --lr_scheduler cosine --seed 42 --sdpa --network_train_unet_only
     ```
   - Recommended dataset: 30–120 images, ~800–1200 total steps, saving checkpoints every 2 epochs for visual comparison.

---

## Phase 6: Everyday User-AI Workflow (No Separate Translation Tool Needed)

For daily image generation, **the user discusses ideas with the AI and the AI writes the CSV directly**:
1. User describes the desired scene, character, count, and aspect ratio in plain language.
2. AI composes prompts in Anima's optimal order: **`rating (safe/sensitive) → trigger → appearance → outfit → pose → scene → camera`** (skip legacy quality spam like `masterpiece`; Anima understands natural English sentences).
3. AI saves the UTF-8-SIG `.csv` order file and waits for the user's "go" signal (or lets the user drag it onto `3.Anima_Batch_Draw`).

---
*Created by **@LowAngleMuse***
<!-- Author-Signature: @LowAngleMuse | Pack: Anima-OneClick-EN | Trace: LAM-ANIMA-20261220 -->
