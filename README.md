<div align="center">

# 🤟 ASL Gesture Recognition
**Computer vision · Deep learning · Transfer learning**

**Portfolio owner & maintainer: [Shubham Tandale](https://github.com/tandaleshubham21)**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-D00000?style=flat-square&logo=keras&logoColor=white)

[Notebook](ASL_PBL_Final.ipynb) · [Visualizations](images/) · [Project report](docs/PBL_Report.docx)

</div>

## Project objective
Explore accessibility-focused image classification of American Sign Language alphabet and digit gestures using EfficientNetB0 transfer learning. This is a gesture-classification prototype, not a full sign-language interpreter.

## Analytical approach

| Stage | Technique |
| --- | --- |
| Preprocessing | Image resizing, normalization and augmentation |
| Feature extraction | EfficientNetB0 transfer learning |
| Training | CNN classification, fine-tuning and regularization |
| Evaluation | Training history, confusion matrix and sample predictions |

## Results
The original documentation reports approximately **95% test accuracy**. This result has not been independently reproduced during the documentation update. See the notebook and evaluation artifacts for supporting evidence.

### Training history
![Training history](images/training_history.png)

### Confusion matrix
![Confusion matrix](images/confusion_matrix.png)

### Example inference
![Inference demo](images/inference_demo.png)

[Additional test samples](images/) · [Project presentation](docs/ASL_PBL.pptx)

## Explore locally

```bash
git clone https://github.com/tandaleshubham21/Sign-Language-Recognition-System.git
cd Sign-Language-Recognition-System
python -m pip install -r requirements.txt
jupyter notebook
```

Open `ASL_PBL_Final.ipynb`. Provide the required training dataset and adjust paths before reproducing the experiment.

## Limitations & roadmap
Static image classification does not establish real-world sign-language translation performance. Lighting, camera angles, signer diversity and motion-dependent gestures may affect accuracy. Future work: document dataset provenance, evaluate signer-independent splits, test real-time inference and conduct accessibility evaluation.

---

**Maintained by Shubham Tandale** · [More analytics projects](https://github.com/tandaleshubham21)
