<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img src="assets/header-light.svg" width="100%" alt="Shrinkhal. I build computer vision systems and test them until the numbers hold up. Medical imaging: 3D CNNs on chest CT scans. A chest CT drawn as points with a detected nodule boxed: 83.6% of nodules found at 1 false alarm per scan, on 135 unseen CT scans.">
</picture>

<p align="center">
<b><a href="https://shrinkhal.in">shrinkhal.in</a></b> &nbsp;|&nbsp; <a href="https://linkedin.com/in/shrinkhal-02761a2b0">LinkedIn</a> &nbsp;|&nbsp; <a href="mailto:me@shrinkhal.in">me@shrinkhal.in</a>
<br/>
Based in Karnataka, from Dehradun. Open to early-career computer vision and machine learning roles in Bengaluru, Hyderabad or remote.
</p>

## In 10 seconds

| Project | What it does | Result on held-out data | Where it fails |
|:--|:--|:--|:--|
| **[Lung nodule detection](https://github.com/Shrinkhal01/2026-lung-nodule-detection)** | Finds nodules in full chest CT scans | **CPM 0.823** (95% CI 0.767 to 0.868). **83.6%** found at 1 false alarm per scan, on **135 unseen scans**, test set opened once | 3 to 6 mm nodules: 63% |
| **[Hybrid explainable AI](https://github.com/Shrinkhal01/Hybrid-Explainable-AI-for-Pulmonary-Nodule-Malignancy-Classification-using-CT-Patches)** | Predicts whether radiologists rated a nodule malignant | **0.901 AUC** from the CT image alone. **Caught a label leak**: a Random Forest's 0.942 fell to 0.666 without it | Heat maps land on the nodule about half the time |

Every number above comes from a script in its repo.

## Featured work

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/Shrinkhal01/2026-lung-nodule-detection"><img src="https://shrinkhal.in/assets/evidence/lung/real-hits.webp" width="100%" alt="Four real test CT patches, each next to its occlusion heat map sitting on the nodule"/></a>
<h3><a href="https://github.com/Shrinkhal01/2026-lung-nodule-detection">Lung nodule detection</a></h3>
A blob detector nominates candidates, a 3D CNN (5-seed ensemble) rejects the vessels, and occlusion maps show where it looked.<br/><br/>
With <b>no learning</b> the same pipeline scores CPM <b>0.058</b>; with the CNN, <b>0.823</b>. Released with a <a href="https://doi.org/10.5281/zenodo.24375373">Zenodo DOI</a>, trained weights, and a <code>predict.py</code> that reads a folder of DICOM slices.<br/><br/>
<code>PyTorch</code> <code>3D CNN</code> <code>FROC</code> <code>Bootstrap CI</code>
</td>
<td width="50%" valign="top">
<a href="https://github.com/Shrinkhal01/Hybrid-Explainable-AI-for-Pulmonary-Nodule-Malignancy-Classification-using-CT-Patches"><img src="https://shrinkhal.in/assets/evidence/hybrid/real-cases.webp" width="100%" alt="Four real test nodules: a true positive, a true negative, a missed cancer and a false alarm, each with its occlusion heat map"/></a>
<h3><a href="https://github.com/Shrinkhal01/Hybrid-Explainable-AI-for-Pulmonary-Nodule-Malignancy-Classification-using-CT-Patches">Hybrid explainable AI</a></h3>
A 3D ResNet-18 fused with a tabular model, against a Random Forest, 5 seeds each.<br/><br/>
3 of its 15 inputs were ratings by the <b>same radiologists who gave the label</b>. Removing them showed the Random Forest was reading the answer key, while the deep models learn from the image. Every heat map is <b>scored</b> against where the nodule really is.<br/><br/>
<code>3D ResNet-18</code> <code>Leakage test</code> <code>Occlusion maps</code>
</td>
</tr>
</table>

<sub>Images: real LIDC-IDRI test cases (CC BY 3.0), good and bad. Research prototypes, not medical devices. Layer-by-layer diagrams on <a href="https://shrinkhal.in/work.html">shrinkhal.in/work</a>.</sub>

### [desk-mentor](https://github.com/Shrinkhal01/desk-mentor): a voice assistant for the Mac

<a href="https://github.com/Shrinkhal01/desk-mentor"><img src="https://raw.githubusercontent.com/Shrinkhal01/desk-mentor/main/docs/look.png" width="100%" alt="The desk-mentor eye in three states: thinking, opening Notes, and giving a hint about a line of code"/></a>

It sees the screen, listens, and helps by voice: it gives hints while you write code, or opens apps and types for you. Risky steps wait for a click on **Confirm**. Over 230 automated tests. Built with Claude as a coding assistant.<br/>
<code>Python</code> <code>Whisper</code> <code>Gemini or Claude</code> <code>macOS</code>

## Skills

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/skills-dark.svg">
  <img src="assets/skills-light.svg" width="100%" alt="Skills. Languages: Python, Java, Bash. Machine learning and vision: PyTorch, TensorFlow, scikit-learn, OpenCV, ONNX Runtime, NumPy, pandas. Medical imaging: pydicom, NiBabel, LIDC-IDRI CT data. Operating systems: macOS, Ubuntu Linux, RHEL (RHCSA training). Tools and delivery: Git, GitHub Actions, Jupyter, Streamlit, Gradio, Matplotlib, pytest.">
</picture>

## How I work

- **Verify everything**: numbers come from scripts, checked on held-out data
- **Show real outputs**: real test images, including the misses and false alarms
- **Explain or it's not done**: heat maps are scored against where the nodule really is
- **Honest evaluation**: multi-seed runs and bootstrap confidence intervals
- **Baselines first**: deep learning must beat a simple method by more than seed noise

## Right now

- Tiny object detection in aerial images, where most objects are only a few pixels wide
- Running detectors on the device itself: **[try YOLOX-Nano in your browser](https://shrinkhal.in/darkroom/)**, 3.5 MB, timed on your own machine. No photo at hand? Press "Try a coffee cup"

## Open source

- **[napari](https://github.com/napari/napari/pull/10043)** (image viewer): an example that compares edge detection filters, under review
- **[PyVista](https://github.com/pyvista/pyvista/pull/9607)** (3D visualization): an example for the measurement widget, under review

## More projects

- **[Morphology on brain MRI](https://github.com/Shrinkhal01/2026-Medical-Image-Morphological-Processing-Using-Brain-MRI)**: Otsu threshold, erosion, dilation, opening and closing, with a [demo in your browser](https://shrinkhal.in/projects/morphology-brain-mri.html)
- **[Real-time object detection](https://github.com/Shrinkhal01/2023-Real-time-Object-Detection-using-TensorFlow-and-OpenCV)** (2023): boxes objects in a live webcam feed with a pre-trained SSD MobileNet v3

<sub>Banner and skills drawn as SVG in this repo, set in Geologica (SIL Open Font License, <a href="assets/LICENSE-Geologica.txt">licence</a>). Logos from Simple Icons (CC0).</sub>
