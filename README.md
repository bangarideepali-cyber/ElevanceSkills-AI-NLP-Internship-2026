# Text-to-Image Generation — ElevanceSkills Internship Learning Project

This repository is a **learning scaffold** for the six assigned topics. It contains runnable starter implementations, setup notes, and a report template. It is not a claim that model training or internship evaluation has already been completed.

## Project map

| Task | Folder | What it demonstrates |
|---|---|---|
| 1 | `task1_finetuning/` | Colab workflow for adapting Stable Diffusion with a small custom image-caption dataset using LoRA |
| 2 | `task2_cgan/` | Conditional GAN that generates simple geometric shapes from category labels |
| 3 | `task3_text_preprocessing/` | Hugging Face tokenizer and text-embedding extraction |
| 4 | `task4_dataset_analysis/` | Dataset inspection workflow for Oxford-IIIT Pet (image labels) and an optional caption dataset |
| 5 | `task5_attention/` | Small cross-attention module showing how text features can condition image features |
| 6 | `task6_pipeline/` | End-to-end text → token IDs → embeddings → conditional GAN image pipeline |

## Important notes

- Use Google Colab with a GPU for Task 1. Full Stable Diffusion fine-tuning is too heavy for many 8 GB RAM laptops.
- Task 1 requires your own permitted images and captions. Do not upload private, copyrighted, or medical images without permission.
- Task 4 distinguishes **class labels** from natural-language captions. Oxford-IIIT Pet has class labels; it is not a caption dataset.
- Tasks 2, 5, and 6 are educational, compact implementations. They are not intended to match the image quality of commercial text-to-image systems.
- Run each task, capture your own outputs, and write the report using what you actually did. Do not claim a run succeeded if it did not.
- Check your internship portal for its exact submission format, deadlines, and rules before submitting.

## Setup

Python 3.10 or 3.11 is recommended. Create a virtual environment, then:

```bash
python -m venv .venv
# Windows:
.venv\\Scripts\\activate
# macOS/Linux:
source .venv/bin/activate

pip install -r requirements.txt
```

For PyTorch, install the build suitable for your machine from https://pytorch.org/get-started/locally/ if the default install does not match your system.

## Suggested order

1. Run Task 3 and Task 4 first.
2. Run Task 2 to understand conditional generation.
3. Run Task 5 and inspect the attention output.
4. Run Task 6 after Task 2–5 are understood.
5. Complete Task 1 in Colab using a small, licensed custom dataset.

## Evidence checklist

- [ ] Python version and package versions
- [ ] Dataset source, license, number of samples, and classes
- [ ] Task 2 training-loss plot and generated shape samples
- [ ] Task 3 token IDs and embedding dimensions
- [ ] Task 4 statistics and sample images
- [ ] Task 5 attention tensor shape / visualization
- [ ] Task 6 prompt, generated output, and pipeline explanation
- [ ] Task 1 Colab training logs and generated sample
- [ ] Final report with honest challenges and outcomes
