🚧 Pipeline Inspection – Anomaly Detection

AI-based system for detecting anomalies in industrial pipelines using computer vision techniques.

🌍 Context & Objective

Pipeline infrastructures (HTB – High Tension / High Pressure systems) require regular inspection to ensure:

🔒 safety
🛠️ operational reliability
💸 cost reduction (preventive maintenance)

Manual inspection is:

slow
error-prone
expensive

👉 This project proposes an automated anomaly detection system based on image analysis.

🧠 Approach

The system leverages:

📸 Computer Vision for defect detection
🤖 Deep Learning models for anomaly classification
📊 Image preprocessing pipeline for noise reduction and normalization
Typical anomalies detected:
cracks
corrosion
leaks
structural defects
🏗️ Project Structure
pipeline_inspection/
│
├── data/                # Image datasets (not included)
├── models/              # Trained models
├── src/
│   ├── preprocessing.py
│   ├── model.py
│   └── inference.py
│
├── notebooks/           # Experiments & analysis
├── requirements.txt
└── README.md
🚀 Installation
# 1. Clone repository
git clone <your-repo-url>
cd pipeline_inspection

# 2. Install dependencies
pip install -r requirements.txt
📂 Dataset

⚠️ Datasets are not included in this repository.

You need to:

download pipeline inspection image datasets
place them inside the data/ folder

Suggested structure:

data/
├── train/
├── test/
└── validation/
⚙️ Usage
python src/inference.py --image path/to/image.jpg
📊 Results (example)
🎯 Detection accuracy: ~XX%
⚡ Inference time: ~XX ms/image
🔍 Robust detection under noisy conditions

(To be updated with your real results)

🛠️ Tech Stack
Python
OpenCV
PyTorch / TensorFlow
NumPy / Pandas
📈 Applications
Industrial inspection
Oil & gas pipelines
Infrastructure monitoring
Predictive maintenance
👤 Author

Romuald AHOMAGNON
Data Scientist | Machine Learning Engineer

