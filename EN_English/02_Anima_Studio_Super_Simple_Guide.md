# 🍌 The Super-Simple Anima AI Art Studio Guide

> Created by **@LowAngleMuse**

You don't need to know coding, complex settings, or technical jargon.
Just think of this setup as **building your own private art studio inside your PC**:

- **The Studio**: ComfyUI (where your artist works)
- **The Artist**: Anima (a fast next-gen anime artist — ~10 seconds per image, and understands full sentences)
- **Reference Notebooks (LoRAs)**: Extra guides you hand the artist (your original character's face, better skin texture, dynamic camera angles, etc.)
- **Order Sheet (CSV File)**: A list of what you want drawn (**you don't write it yourself — just chat with your AI and let it write the CSV for you!**)

---

## 🛠️ First-Time Setup: Just 1 Step (Let Your AI Install Everything)

You don't need to click any installers yourself:
1. Open an AI assistant that can operate your PC (e.g., Antigravity, Claude Code, Cursor).
2. Hand it the companion file **`01_AI_Auto_Install_and_Setup_Blueprint.md`** in this folder and say:
   > **"Follow this blueprint: check my PC first, install the entire Anima studio and tools for me (please localize all shortcut names, folders, and output filenames into my language), and generate one test image to confirm everything works."**
3. Grab a drink while it sets everything up. When done, an **`AI-ANIMA`** folder will appear on your Desktop with all shortcuts ready!

> 💡 **PC Requirements**: Windows PC + NVIDIA GPU (**4GB+ VRAM** works smoothly with auto low-VRAM mode, e.g., RTX 3050 4GB; **8GB+ VRAM** for full speed; **12GB+ VRAM** if you also want to train your own character LoRAs). Your AI will check this automatically in Step 1.

---

## 🎨 Everyday Drawing: Just 3 Steps

Open the **`AI-ANIMA`** folder on your Desktop. You only need three buttons:

### Step 1: Open the Studio
Double-click **`1.Start_Anima`**.
Wait 10–20 seconds until your browser pops up — that means the artist is clocked in!
*(You don't need to touch any of the complicated boxes in the browser.)*

### Step 2: Chat with Your AI to Create an Order Sheet (CSV)
Just talk normally to your AI, for example:
> "I want 5 portrait illustrations of a fantasy elf girl reading in a library and exploring ancient ruins. Please write an Anima batch CSV order file for me."

Your AI will write clean, accurate prompts and save a `.csv` order file.

### Step 3: One-Click Draw & Collect Your Art!
- **Easy Way A**: Drag and drop the `.csv` file onto **`3.Anima_Batch_Draw`** — the artist will draw every image in order automatically!
- **Ultra-Lazy Way B**: Just tell your AI **"Run this CSV for me!"** — you don't even have to drag anything!

When finished, open **`Output_Images`**. Every picture is already auto-sorted into **`SFW`** / **`NSFW`** and **character folders**, saved as compact JPGs with the date and description right in the filename!

> ⚠️ **Close the Studio When Done**: Double-click **`2.Stop_Anima`** to free your graphics card so games and other apps run smoothly.

---

## 🧬 Want the Artist to Learn Your Own Original Character? (LoRA Training)

To lock in your OC's face, hair, and outfit:
1. Put **30–100 clear images** of your character (various angles and expressions) into one folder.
2. Tell your AI:
   > **"My character's images are in (paste folder path). Name them '___', and follow the setup blueprint to train a custom Anima LoRA notebook for me."**

Your AI will handle the training automatically (~30–90 minutes depending on GPU) and add your new character directly into the studio!

---

## 🆘 Quick Troubleshooting

- **Q: How do I find the exact prompt and seed from an older picture?**
  👉 Open `Output_Images\Logs_and_Docs\generation_log.csv` in Excel. Every image's date, folder, seed, and full prompt are logged automatically!
- **Q: How do I add new skills (skin texture, lighting, pose LoRAs)?**
  👉 Search Civitai for **`Anima`** LoRAs, download the `.safetensors` file, and drop it into the **`LoRA_Notebooks`** shortcut on your Desktop (or just send the URL to your AI).
- **Q: Batch drawing does nothing or errors out?**
  👉 90% of the time, you forgot to click **`1.Start_Anima`** first! Start the studio, then run your CSV.
- **Q: Stuck or graphics card feels sluggish?**
  👉 Double-click **`2.Stop_Anima`**, wait 5 seconds, and double-click **`1.Start_Anima`** to restart cleanly.
- **Q: Can I run another AI art app (like Forge) at the same time?**
  👉 **No!** Running two at once will overload your GPU memory. Always close one before starting the other.

---
*Created by **@LowAngleMuse***
<!-- Author-Signature: @LowAngleMuse | Pack: Anima-OneClick-EN-Guide | Trace: LAM-ANIMA-20261220 -->
