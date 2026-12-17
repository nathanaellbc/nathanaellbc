<a href="https://natzx.dev">
  <img src="assets/banner.png" alt="I make lighter models that hold up. Nathanael Billy Christiano, ML engineer and researcher, Jakarta." width="100%">
</a>

<br>

I make models smaller, faster and cheaper to run, and I check with proper statistics that they still give the same answer.

Computer Science student at **BINUS University** (data science minor, CGPA 3.80, class of 2027), **AI R&D intern** at Agung Sedayu Group, exchange semester at Universiti Malaya, three IEEE papers so far.

[**natzx.dev**](https://natzx.dev) &nbsp;·&nbsp; [LinkedIn](https://www.linkedin.com/in/nathanaellbc) &nbsp;·&nbsp; [nathanaelbilly.c@gmail.com](mailto:nathanaelbilly.c@gmail.com)

<br>

## `01` &nbsp;Selected work

| | Project | What it is |
|:--|:--|:--|
| **`95s→11s`** | [**gammā**](https://gammalanding-three.vercel.app/)<br><sub>On-device ML · solo</sub> | A spectral film simulation app for web and iOS. Depth, object removal and matting models run on the phone itself. A 19.7 MP develop dropped from 95 s to 11 s once the film shaders ran natively on Metal instead of inside WebKit. |
| **`3.37M`** | [**Alzheimer's MRI**](https://natzx.dev/papers/icdees-2026.pdf)<br><sub>Undergraduate thesis · IEEE ICDEES 2026</sub> | A leakage-free re-evaluation of four CNNs on OASIS. A 3.37M-parameter MobileNet-V1 holds up against ResNet-50 and a 7.58M fusion hybrid: 28 ms per slice on a 4-core CPU. |
| **`0.92`** | [**Brain tumour detection**](https://doi.org/10.1109/AiDAS67696.2025.11213764)<br><sub>AI engineer · IEEE AiDAS 2025</sub> | Fine-tuned YOLOv11 on BraTS 2021: a light, real-time detector instead of a heavy segmentation network. `mAP@0.5` 0.92, Dice 0.89 on the whole tumour. |
| **`300s→<15s`** | **Local translation**<br><sub>Agung Sedayu Group</sub> | Benchmarked quantized local models against hosted APIs on a 6-core CPU server and kept the fast, cheap one. No server upgrade. |

## `02` &nbsp;Papers

- **Fine-Tuned YOLOv11 for Brain Tumor Detection and Classification from Multi-View MRI Scans**<br>
  <sub>IEEE AiDAS 2025, pp. 499–504 · Scopus-indexed · [doi:10.1109/AiDAS67696.2025.11213764](https://doi.org/10.1109/AiDAS67696.2025.11213764)</sub>
- **Hyperparameter Optimized Lightweight and Hybrid Deep Neural Network for Alzheimer Disease Classification**<br>
  <sub>IEEE ICDEES 2026 · accepted · [camera-ready PDF](https://natzx.dev/papers/icdees-2026.pdf)</sub>
- **Evaluating the Impact of Optuna-Based Hyperparameter Optimization on Deep Learning Models for Alzheimer's Disease Classification**<br>
  <sub>IEEE ICDXA 2026 · accepted · [camera-ready PDF](https://natzx.dev/papers/icdxa-2026.pdf)</sub>

## `03` &nbsp;How I work

- **Measure before rewriting.** The 95 s develop wasn't slow shaders: most of the GPU work was tile overlap forced by a memory limit.
- **No difference is a finding.** If a hybrid isn't significantly better than one small model, ship the small model.
- **Accuracy can lie.** Always answering "healthy" scores 87.6% on my thesis test set but only 0.311 macro F1, so I report the metric that can't be gamed.

## `04` &nbsp;Toolkit

```
models     PyTorch · TensorFlow / Keras · Ultralytics YOLO · Optuna
on-device  Core ML · ONNX · TFLite · int8 / q4 quantization · llama.cpp · CTranslate2
apps       Swift · TypeScript · WebGPU / WGSL · Next.js
```

<br>

<a href="https://natzx.dev#contact">
  <img src="assets/footer.png" alt="Let's build something lighter." width="100%">
</a>

<p align="center"><sub>Open to full-time ML engineering and research roles, in Indonesia or abroad.</sub></p>
