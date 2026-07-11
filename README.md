# PlantLens-AI

PlantLens-AI is an ongoing computer vision project that aims to identify plant species from leaf images using deep learning. The system will predict the plant's scientific name and provide additional information such as common name, botanical classification, medicinal properties, and traditional uses.

## Project Status

**Current Stage:** Planning & Development

The repository currently contains the project design, workflow, and implementation roadmap. Model training and application development are in progress.

---

## Motivation

Plant identification often requires botanical knowledge, making it difficult for students, gardeners, researchers, and farmers to recognize unknown plants.

This project aims to simplify the identification process by combining image classification with a structured plant information database.

---

## Proposed Features

- Upload an image of a plant leaf
- Predict the plant species using a deep learning model
- Display:
  - Scientific Name
  - Common Name
  - Botanical Family
  - Medicinal Properties
  - Traditional Uses
- Show prediction confidence
- Maintain a searchable history of identified plants

---

## Planned Workflow

1. User uploads a leaf image.
2. The image is preprocessed before inference.
3. A trained convolutional neural network classifies the plant species.
4. The predicted label is matched with plant metadata.
5. The application displays the complete plant profile.

---

## Tech Stack

| Category | Technology |
|----------|------------|
| Language | Python |
| Machine Learning | TensorFlow / PyTorch |
| Computer Vision | OpenCV |
| Backend | Flask / FastAPI |
| Frontend | HTML, CSS, JavaScript |
| Database | SQLite / MongoDB |
| Dataset | PlantVillage Dataset |

---

## Repository Structure

```
PlantLens-AI/
│
├── dataset/
├── models/
├── notebooks/
├── backend/
├── frontend/
├── docs/
├── requirements.txt
└── README.md
```

---

## Future Scope

- Mobile application support
- Plant disease detection
- Offline image prediction
- Multi-language interface
- QR code-based plant information
- Cloud deployment

---

## Current Progress

- Project idea finalized
- Problem statement defined
- System workflow designed
- Technology stack selected
- Dataset research completed

Next milestone:
- Dataset preparation and model training

---

## License

This project is intended for educational and research purposes.

---

## Author

**Sai Keerthana Matam**

B.Tech Computer Science and Engineering
