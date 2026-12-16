# Hi, I'm Shrinkhal

I build computer vision systems and test them until the numbers hold up.
My strongest area is medical imaging: 3D CNNs on chest CT scans.

Based in Karnataka, from Dehradun. Open to early-career computer vision and machine learning roles.

[shrinkhal.in](https://shrinkhal.in) | [LinkedIn](https://linkedin.com/in/shrinkhal-02761a2b0) | [me@shrinkhal.in](mailto:me@shrinkhal.in)

---

## Featured work

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/Shrinkhal01/2026-lung-nodule-detection"><img src="https://shrinkhal.in/assets/evidence/lung/real-hits.webp" width="100%" alt="Four real test CT patches, each next to its occlusion heat map sitting on the nodule"/></a>
<h3><a href="https://github.com/Shrinkhal01/2026-lung-nodule-detection">Lung nodule detection</a></h3>
Finds nodules in full chest CT scans.<br/>
<b>83.6%</b> found at 1 false alarm per scan, on <b>135 unseen scans</b>.<br/>
Weak spot: nodules under 6 mm.<br/><br/>
<code>PyTorch</code> <code>3D CNN</code> <code>Occlusion maps</code>
</td>
<td width="50%" valign="top">
<a href="https://github.com/Shrinkhal01/Hybrid-Explainable-AI-for-Pulmonary-Nodule-Malignancy-Classification-using-CT-Patches"><img src="https://shrinkhal.in/assets/evidence/hybrid/real-cases.webp" width="100%" alt="Four real test nodules: a true positive, a true negative, a missed cancer and a false alarm, each with its occlusion heat map"/></a>
<h3><a href="https://github.com/Shrinkhal01/Hybrid-Explainable-AI-for-Pulmonary-Nodule-Malignancy-Classification-using-CT-Patches">Hybrid explainable AI</a></h3>
Predicts whether radiologists rated a nodule malignant.<br/>
<b>Caught a label leak</b>: 3 inputs were made by the same readers as the label. Without them: <b>0.901 AUC</b>.<br/>
Weak spot: the heat maps land on the nodule about half the time.<br/><br/>
<code>3D ResNet-18</code> <code>Occlusion maps</code> <code>Leakage test</code>
</td>
</tr>
</table>

Real outputs and layer-by-layer diagrams for both: [shrinkhal.in/work](https://shrinkhal.in/work.html).
Images are real LIDC-IDRI test cases (CC BY 3.0), good and bad. Research prototypes, not medical devices.

## More projects

- **[Morphology on brain MRI](https://github.com/Shrinkhal01/2026-Medical-Image-Morphological-Processing-Using-Brain-MRI)**: Otsu threshold, erosion, dilation, opening and closing, with an in-browser demo
- **[Accident detection](https://github.com/Shrinkhal01/2024-ML-Public-version)** (BTech, 2024): flags accident frames in video and sends an alert; about **82%** accuracy
- **[Real-time object detection](https://github.com/Shrinkhal01/2023-Real-time-Object-Detection-using-TensorFlow-and-OpenCV)** (2023): boxes objects in a live webcam feed with a pre-trained SSD MobileNet v3

## Right now

- Tiny object detection in aerial images, where most objects are only a few pixels wide
- Running detectors on the device itself: ONNX models in the browser, timed per stage

## How I work

- **Verify everything**: numbers come from scripts, checked on held-out data
- **Show real outputs**: real test images, including the misses and false alarms
- **Explain or it's not done**: heat maps are scored against where the nodule really is
- **Honest evaluation**: multi-seed runs and bootstrap confidence intervals
- **Baselines first**: deep learning must beat a simple method by more than seed noise

## Toolkit

- **ML and vision**: Python, PyTorch, TensorFlow, scikit-learn, OpenCV, ONNX Runtime
- **Systems**: Linux (Ubuntu, and RHEL with RHCSA training), Bash, Git, GitHub Actions
