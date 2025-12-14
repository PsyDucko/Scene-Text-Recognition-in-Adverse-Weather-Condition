# Weather-Robust Scene Text Recognition System

This repository presents a deep learning–based **Scene Text Recognition (STR)** system designed to operate reliably under **adverse weather conditions** such as rain and snow. The work addresses the degradation in OCR performance caused by blur, glare, noise, and low visibility in real-world environments.

---

## 1. Problem Statement

Scene Text Recognition in uncontrolled outdoor environments is challenging due to:
- Complex backgrounds and irregular text geometries
- Low resolution and motion blur
- Glare caused by wet surfaces
- Errors introduced by traditional OCR systems

The objective of this project is to develop a **weather-aware STR pipeline** that remains robust under such adverse visual conditions.

---

## 2. Methodology and Architecture

The proposed system uses a **multi-modal fusion architecture** consisting of:

- **CLIP (Vision Transformer)** for extracting robust visual representations from images
- **BART (Denoising Transformer)** for correcting noisy OCR text
- **Fusion Layer** to align and combine visual and textual embeddings into a shared representation space

### Key Design Choices
- Synthetic weather augmentation to simulate rain and snow
- Noise dropout during training to prevent over-dependence on OCR input
- Contrastive alignment between visual and textual feature spaces

---

## 3. Dataset

### 3.1 Base Dataset
- **IIIT5K**
  - 5,000 cropped word images
  - Real-world scenes such as signboards, banners, and shop names
  - Case-sensitive ground truth annotations

### 3.2 Synthetic Weather Augmentation
Since IIIT5K does not include adverse weather conditions, synthetic augmentation was applied:

- **Rain Augmentation**: Directional streaks with variable density and thickness
- **Snow Augmentation**: Random white particle noise with blur

Each original image was augmented twice, resulting in a weather-aware training dataset.

---

## 4. Training Strategy

- OCR noise dropout applied to 40% of training samples
- Visual features extracted using CLIP
- Noisy OCR text encoded using BART
- Fused embeddings decoded to generate corrected text
- Contrastive loss used to align fused embeddings with ground-truth text embeddings

---

## 5. Evaluation and Results

The proposed model was evaluated using standard STR metrics:
- Character Error Rate (CER)
- Word Error Rate (WER)
- Exact Match Accuracy
- Character-Level Accuracy

The system demonstrates improved robustness under adverse weather conditions compared to baseline OCR and STR models such as TrOCR, MGPSTR, and Tesseract OCR.

---

## 6. Limitations

- Strong performance on dictionary-based words
- Reduced accuracy on non-dictionary or uncommon words
- Performance can be further improved using real-world adverse weather datasets

---

## 7. Pretrained Models

Due to repository size constraints, trained model checkpoints are hosted externally.

**Google Drive Link:**  
https://drive.google.com/file/d/1u8hXrcbE-cO-ERm9ENq6JSlSbWcrSpR5/view?usp=drive_link

Please ensure appropriate access permissions are enabled before downloading.

---

## 8. Team Members

This project was completed as a group effort by:

- Aryan
- Om
- Aditya
- Harshit
- Bhumika

---

## 9. Acknowledgements

- IIIT5K Dataset
- OpenAI CLIP
- Facebook AI BART
- Hugging Face Transformers
