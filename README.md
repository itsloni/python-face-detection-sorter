# Python Face Detection Sorter

A production-ready Python computer vision automation utility that recursively scans input directories, detects human faces using OpenCV Haar Cascades, and automatically filters matching images into a dedicated output directory.

## Key Engineering Features
* **Automated Face Detection Pipeline:** Uses OpenCV's `CascadeClassifier` to scan image batches and isolate photos containing human faces.
* **Environment-Agnostic Pathing:** Uses `pathlib` anchored to `__file__` so paths execute reliably across different operating systems.
* **Structured Observability:** Implements Python's `logging` module to stream live progress to the terminal and record an audit trail in `app.log`.
* **Fault Tolerance:** Validates directory and model existence and safely skips unreadable or corrupted files during batch runs.

## Setup & Usage

1. **Clone the repository and install dependencies:**
   ```bash
   git clone https://github.com/itsloni/python-face-detection-sorter.git
   cd python-face-detection-sorter
   pip install -r requirements.txt
   ```
2. **Add source images** to the `raw-images-to-detect/` folder and ensure **`faces.xml`** is present in the root directory.
3. **Run the script:**
   ```bash
   python main.py
   ```
