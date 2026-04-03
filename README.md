

https://github.com/user-attachments/assets/333797f0-f103-4373-90e5-a1021c9cc1a6

# AI Avatar Local Deployment & Optimization 🚀

This repository documents the local implementation and optimization of the **SadTalker** deep learning model. This module is a core component of my larger project: **"Automated PDF-to-Video Generation."**

## 📌 Project Overview
The goal of this module is to transform a single static image and an audio file into a highly synchronized talking head video. Unlike cloud-based solutions, this implementation runs entirely on a **local environment**, ensuring data privacy and removing dependency on external APIs.

## 🛠 Technical Challenges & Solutions
During the deployment on a Windows environment, several engineering hurdles were overcome:

* **Python Environment Management:** Resolved version conflicts between `numpy`, `scipy`, and `PyTorch` by standardizing the environment on **Python 3.10**.
* **Dependency Surgery:** Manually patched library issues (specifically in `basicsr` and `numpy`) to ensure compatibility with modern hardware.
* **Media Pipeline Integration:** Integrated **FFmpeg** for seamless audio-visual encoding and standardized the output to `yuv420p` pixel format for cross-platform compatibility (LinkedIn/Web).
* **Quality Optimization:** Fine-tuned inference parameters (`--preprocess crop`, `--expression_scale 1.3`, and `--enhancer gfpgan`) to achieve superior lip-sync accuracy and facial clarity.

## 🚀 How to Run (Local Setup)
1. **Clone the repo:** `git clone https://github.com/OpenTalker/SadTalker.git`
2. **Setup Virtual Env:** `python -m venv venv` and `source venv/Scripts/activate`
3. **Install Requirements:** `pip install -r requirements.txt`
4. **Download Models:** Run the `scripts/download_models.sh` (or manual download for Windows).
5. **Generate Video:**
   ```bash
   python inference.py --driven_audio ./voice.wav --source_image ./image.jpg --result_dir ./results --still --preprocess crop --enhancer gfpgan
