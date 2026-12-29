<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2a0a4a,50:6b21a8,100:db2777&height=180&section=header&text=Sage-Forecast&fontColor=ffffff&fontSize=40&fontAlignY=35&desc=Temperature%20forecasting%20under%20extreme%20sensor%20loss&descAlignY=58" alt="Sage-Forecast" />

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white) ![LightGBM](https://img.shields.io/badge/LightGBM-00A86B?style=for-the-badge) ![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

**[🚀 Live website](https://nirban-roy.github.io/Sage-Forecast/)**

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
    classDef input fill:#2a0a4a,stroke:#16052a,color:#FFFFFF,stroke-width:2px,font-weight:bold
    classDef process fill:#6b21a8,stroke:#2a0a4a,color:#FFFFFF,stroke-width:2px,font-weight:bold
    classDef data fill:#9d4edd,stroke:#5a189a,color:#FFFFFF,stroke-width:2px,font-weight:bold
    classDef decision fill:#db2777,stroke:#831843,color:#FFFFFF,stroke-width:2px,font-weight:bold
    classDef safe fill:#be185d,stroke:#6d0f36,color:#FFFFFF,stroke-width:2px,font-weight:bold
    classDef store fill:#475569,stroke:#1e293b,color:#FFFFFF,stroke-width:2px,font-weight:bold
    classDef output fill:#2e7d32,stroke:#14401a,color:#FFFFFF,stroke-width:2px,font-weight:bold
```

## 📊 Results

Average error in degrees Celsius, 15 minutes ahead (lower is better).

| Method | Complete data | Half the boxes silent | Half the sensors lost |
|---|---|---|---|
| Ours, gated experts | 0.433 | **2.486** | 2.462 |
| LightGBM with neighbours | **0.418** | 3.545 | 3.555 |
| Graph network | 0.430 | 3.145 | **2.202** |
| Graph WaveNet style | 0.440 | 3.135 | 2.272 |
| Persistence | 0.533 | 3.606 | 3.615 |

The gated model is the most accurate when whole boxes go silent. On complete data, boosted trees with neighbours are slightly better. 

**[📁 All results](results/)**: every number is in [`all_results.txt`](results/all_results.txt) and [`results.json`](results/results.json). The [live website](https://nirban-roy.github.io/Sage-Forecast/#results) shows them as drop-down tables.

## ▶️ Run it

**[⬇ Download the code as ZIP](https://github.com/Nirban-Roy/Sage-Forecast/archive/refs/heads/main.zip)**

<img src="figures/run-it.svg" alt="Download the code as a compressed folder and extract it. Open code/sage_forecast.ipynb in Jupyter or Kaggle with a graphics processor and attach the data set. Press Run All. Missing packages install on their own." width="640">

The data set is not part of this repository. Results of a new run can differ slightly.

## 🗂️ Directory structure

```text
Sage-Forecast/
├── code/
│   └── sage_forecast.ipynb
├── diagrams/
│   └── architecture.drawio
├── figures/
│   ├── architecture.png
│   ├── loss_15min.png
│   └── run-it.svg
├── results/
│   ├── all_results.txt
│   └── results.json
└── index.html
```

<div align="center">

Made by **[Nirban Roy](http://www.nirbanroy.com)**

</div>
