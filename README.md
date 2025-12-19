Security Audit: Adversarial Assessment of AI Systems
Author: Daniel Saforo
Course: CSC 616: AI & ML Security
Institution: Sullivan University
Date: December 2025
🛡️ Project Overview
This repository contains the source code and technical artifacts for a comprehensive security audit of machine learning systems. The project adopts a multi-modal testing strategy, evaluating vulnerabilities across two distinct domains:
Malware Detection (Tabular Data): A Random Forest classifier trained on the EMBER 2024 dataset. Tested against adversarial evasion attacks.
Computer Vision (Image Data): A CNN trained on the MNIST dataset. Tested against supply chain poisoning and hardened with Differential Privacy.
The goal of this audit was to demonstrate "Gray Box" vulnerability and validate the efficacy of defensive controls like Activation Clustering and DP-SGD.
📂 Repository Structure

Plaintext


├── Phase_1_Malware_Evasion/
│   ├── 01_Baseline_RandomForest.ipynb   # Training the target model (92.5% acc)
│   └── 02_RedTeam_PGD_Attack.ipynb      # Surrogate PGD Attack (Degraded acc to 77%)
│
├── Phase_2_Supply_Chain_Poisoning/
│   ├── 01_BadNets_Attack_MNIST.ipynb    # Injecting Backdoor (100% Attack Success Rate)
│   └── 02_Defense_ActivationCluster.ipynb # Anomaly Detection (Reduced ASR to 9.6%)
│
├── Phase_3_Privacy/
│   └── 01_Differential_Privacy.ipynb    # Privacy-preserving training with Opacus
│
├── requirements.txt                     # List of python dependencies
└── README.md                            # Project documentation


🚀 Getting Started
Prerequisites
Python: 3.10 or higher
Hardware: This project was optimized for an AMD Radeon RX 9070 XT using PyTorch DirectML/ROCm. The code is compatible with NVIDIA CUDA or CPU-only environments (though CPU training will be significantly slower).
Installation
Clone the repository:
Bash
git clone https://github.com/YOUR_USERNAME/AI-Security-Audit.git
cd AI-Security-Audit


Install the required dependencies:
Bash
pip install -r requirements.txt


How to Run
Jupyter Notebook: Navigate to any phase folder and launch the notebooks.
Bash
jupyter notebook Phase_1_Malware_Evasion/01_Baseline_RandomForest.ipynb


Note on EMBER: The Phase 1 notebooks utilize the EMBER 2024 dataset via Hugging Face streaming to avoid large downloads. Ensure you have an active internet connection.
🧪 Key Findings & Results
Phase I: Evasion Attacks (Malware)
We implemented a Surrogate Model Attack, training a differentiable Logistic Regression model to generate adversarial examples via Projected Gradient Descent (PGD) and transferring them to the black-box Random Forest.
Metric
Baseline
Under PGD Attack
Impact
Accuracy
92.50%
77.00%
-15.50%

Phase II: Supply Chain Poisoning (Vision)
We simulated a "BadNets" supply chain attack by injecting a 4x4 pixel white trigger into 10% of the training data.
Metric
Compromised Model
After Defense (Clustering)
Improvement
Attack Success Rate (ASR)
100.00%
9.64%
-90.36%

Phase III: Privacy Preservation
We utilized Opacus to train a differentially private model ($\epsilon=50$), securing it against model inversion attacks.
Result: 84.00% Accuracy (vs 99% baseline)
Trade-off: 15% utility loss for mathematical privacy guarantee.
🛠️ Tech Stack
Core: Python, PyTorch, Scikit-Learn, NumPy, Pandas
Security Libraries:
Adversarial Robustness Toolbox (ART): For Evasion and Poisoning attacks.
Opacus: For Differentially Private Stochastic Gradient Descent (DP-SGD).
Visualization: Matplotlib, Seaborn
⚠️ Disclaimer
This code is provided for educational and research purposes only. The adversarial examples and poisoning techniques demonstrated herein are designed to test the robustness of local, isolated systems. Do not use these tools against production systems without authorization.
