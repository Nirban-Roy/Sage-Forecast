<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1b4c,50:1e4fbf,100:00a8b5&height=180&section=header&text=Borrowing%20from%20Neighbors&fontColor=ffffff&fontSize=40&fontAlignY=35&desc=Temperature%20forecasting%20under%20extreme%20sensor%20loss&descAlignY=58" alt="Borrowing from Neighbors" />

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white) ![LightGBM](https://img.shields.io/badge/LightGBM-00A86B?style=for-the-badge) ![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

</div>

A forecaster for sensor node temperature that keeps working when many readings are missing, by borrowing from other zones and other nodes.

## ✨ Features

| | |
|---|---|
| 🌡️ **Short range forecast** | Node temperature 5, 15, 30 and 60 minutes ahead |
| 🕳️ **Built for gaps** | Missing readings are marked, never silently filled |
| 🧠 **Four experts** | Boosted trees, attention across zones, a sensor graph and climatology |
| 🎚️ **Availability gate** | Trust in each expert changes with what can still be seen |
| ⚖️ **Fair comparison** | Same data, splits and loss masks for every method |
| 🧪 **Stress tests** | Channel loss, node loss and nodes never seen in training |

## 🔄 How it works

```mermaid
flowchart LR
    A(["Sensor<br/>window"]):::input --> B["Four<br/>experts"]:::process
    A --> C[/"Data<br/>availability"/]:::data
    C --> D["Gate"]:::process
    B --> D
    D --> E{"Readings<br/>lost?"}:::decision
    E -- "Yes" --> F["Lean on<br/>neighbours"]:::safe
    E -- "No" --> G["Lean on own<br/>history"]:::process
    F --> H(["Temperature<br/>forecast"]):::output
    G --> H
    L[("Training<br/>period")]:::store -.-> B
    classDef input fill:#0d1b4c,stroke:#050c24,color:#FFFFFF,stroke-width:2px,font-weight:bold
    classDef process fill:#1e4fbf,stroke:#0d1b4c,color:#FFFFFF,stroke-width:2px,font-weight:bold
    classDef data fill:#00838f,stroke:#004d55,color:#FFFFFF,stroke-width:2px,font-weight:bold
    classDef decision fill:#f28c28,stroke:#8a4a0a,color:#FFFFFF,stroke-width:2px,font-weight:bold
    classDef safe fill:#c2562f,stroke:#6e2a12,color:#FFFFFF,stroke-width:2px,font-weight:bold
    classDef store fill:#6b4c9a,stroke:#3a2760,color:#FFFFFF,stroke-width:2px,font-weight:bold
    classDef output fill:#2e7d32,stroke:#14401a,color:#FFFFFF,stroke-width:2px,font-weight:bold
```

## ▶️ Run it

1. **[Download the code as ZIP](https://github.com/Nirban-Roy/Borrowing-from-Neighbors/archive/refs/heads/main.zip)** and unzip it.
2. Open `code/borrowing_from_neighbors.ipynb` in Jupyter or Kaggle (GPU) and attach the data set.
3. Press **Run All**. Missing packages install on their own.

The data set is not part of this repository. Results of a new run can differ slightly.

## 🗂️ Directory structure

```text
Borrowing-from-Neighbors/
├── code/
│   └── borrowing_from_neighbors.ipynb
├── diagrams/
│   └── architecture.drawio
└── figures/
    └── architecture.png
```

<div align="center">

Made by **[Nirban Roy](http://www.nirbanroy.com)**

</div>
