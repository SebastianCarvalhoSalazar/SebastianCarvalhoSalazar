# Hi, I'm Sebastian Carvalho Salazar 👋

**Machine Learning Engineer · MLOps · DSP & Audio Engineer** — Medellín, Colombia 🇨🇴

I build machine learning systems that run in production and stay reliable over time.
I have 5+ years of experience shipping models in e-commerce, fintech, health tech and IoT.
I am a sound engineer by training, so signal processing is at the core of how I work:
from real-time audio algorithms to anomaly detection on sensor data.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-sebastian--carvalho-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/sebastian-carvalho)

---

## What I do

- 🚀 **Production ML & MLOps** — I deploy and maintain models on an ML platform: input validation, scoring
  pipelines, versioning and documentation (RFCs and ADRs). I keep 20+ production models secure and up to date.
- 📉 **Monitoring & drift** — I detect drift with PSI/CSI and with domain-classifier methods. I automated
  segmented SHAP explainability so it works for any model in a domain, not just one.
- 🧩 **Foundation-model embeddings** — I took embeddings from proof of concept to standard production features,
  with drift checks and version control.
- 🤖 **Generative AI for engineering teams** — RAG support agents, MCP server integrations and quality evaluation
  with golden sets.
- 🎧 **DSP & audio ML** — I led a real-time noise measurement algorithm for an IoT device that was certified as a
  **Class 1 sound level meter**. I have also built ML for respiratory health from acoustic and accelerometer signals.
- 🩺 **Clinical-grade validation** — patient-level cross-validation, PPV/NPV, likelihood ratios and Bland-Altman
  analysis, aligned with FDA Good Machine Learning Practice.

---

## Featured projects

| Project | What it is | Stack |
|---|---|---|
| [**dsp-anomaly-detection**](https://github.com/SebastianCarvalhoSalazar/dsp-anomaly-detection) | Real-time audiovisual anomaly detection. Wavelet and scattering features, online Isolation Forest with drift detection, audio + video late fusion, and Wav2Vec 2.0 / DINOv2 embeddings for similarity search. | Python · PyTorch · Kymatio · FAISS · FastAPI · React |
| [**DirectivityTurntable**](https://github.com/SebastianCarvalhoSalazar/DirectivityTurntable) | Automated turntable that measures the directivity (polar patterns) of loudspeakers. Hexagonal architecture with contract and architecture tests. | Python · Arduino · pytest |
| [**OpenSource-ML-HousingAPI**](https://github.com/SebastianCarvalhoSalazar/OpenSource-ML-HousingAPI) | End-to-end MLOps project: reproducible pipelines, experiment tracking, REST API, UI and monitoring. | MLflow · FastAPI · Streamlit · Docker |
| [**Sentiment-Binary-Classifier-MLops-Pipeline**](https://github.com/SebastianCarvalhoSalazar/Sentiment-Binary-Classifier-MLops-Pipeline) | Sentiment classification with automatic retraining and drift monitoring. | Airflow · MLflow · Evidently · FastAPI · Docker |
| [**AutoencoderMetroAnomalyApp**](https://github.com/SebastianCarvalhoSalazar/AutoencoderMetroAnomalyApp) | Time-series anomaly detection on Medellín Metro ridership with autoencoders. | TensorFlow · Streamlit |

🔊 **Electroacoustic simulation suite (Python):** three repositories that form one chain, from
loudspeaker physics validated against measurements to array filter design and an interactive simulator.

```mermaid
flowchart LR
  ASM["<b>AcousticSourceModeling</b><br/>loudspeaker and duct physics"]
  ABF["<b>AcousticBeamforming</b><br/>sound-zone filter design"]
  SIM["<b>ElectroacousticSimulator</b><br/>interactive web app"]
  ASM -- "source bank file (.npz v1)" --> ABF
  ASM -- "Python API" --> SIM
  ABF -- "Python API" --> SIM
```

| Project | What it is | Stack |
|---|---|---|
| [**AcousticSourceModeling**](https://github.com/SebastianCarvalhoSalazar/AcousticSourceModeling) | Thiele–Small loudspeaker, lossy duct and Thévenin source models checked against impedance and pressure measurements; Monte Carlo banks of real, varying drivers. Started as a sound-engineering thesis (2020, with F. Carvajal Sánchez; the MATLAB code is archived in `legacy/`). | Python · NumPy · SciPy · pytest |
| [**AcousticBeamforming**](https://github.com/SebastianCarvalhoSalazar/AcousticBeamforming) | Sound-zone filter design for compact loudspeaker arrays (robust pressure matching, Tikhonov, acoustic contrast control) designed to keep working when drivers differ from unit to unit. Based on a research paper. | Python · NumPy · SciPy · pytest |
| [**ElectroacousticSimulator**](https://github.com/SebastianCarvalhoSalazar/ElectroacousticSimulator) | Interactive simulator built on the two packages: loudspeaker, tube and array pages with the measurements overlaid. | Python · Streamlit · Plotly |

🎛️ **Audio plugins (C++ / JUCE):**
[WavetableSynthesis](https://github.com/SebastianCarvalhoSalazar/WavetableSynthesis) ·
[8BandEQ](https://github.com/SebastianCarvalhoSalazar/8BandEQ) ·
[RealTimeConvolver](https://github.com/SebastianCarvalhoSalazar/RealTimeConvolver) ·
[ReverberationT60](https://github.com/SebastianCarvalhoSalazar/ReverberationT60)

🔊 **Acoustics research (MATLAB):**
[VibrationModes](https://github.com/SebastianCarvalhoSalazar/VibrationModes) ·
[FDTD](https://github.com/SebastianCarvalhoSalazar/FDTD)

---

## Tech stack

**ML & GenAI**
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikit-learn&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![XGBoost](https://img.shields.io/badge/XGBoost-189FDD?style=flat-square)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)

**MLOps & serving**
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Airflow](https://img.shields.io/badge/Airflow-017CEE?style=flat-square&logo=apacheairflow&logoColor=white)
![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=flat-square&logo=mlflow&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

**Cloud & data**
![Google Cloud](https://img.shields.io/badge/Google%20Cloud-4285F4?style=flat-square&logo=googlecloud&logoColor=white)
![BigQuery](https://img.shields.io/badge/BigQuery-669DF6?style=flat-square&logo=googlebigquery&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)

**DSP & audio**
![MATLAB](https://img.shields.io/badge/MATLAB-E16737?style=flat-square&logo=mathworks&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![JUCE](https://img.shields.io/badge/JUCE-8DC63F?style=flat-square&logo=juce&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino-00878F?style=flat-square&logo=arduino&logoColor=white)
![Wavelets](https://img.shields.io/badge/Wavelets%20%26%20Scattering-008080?style=flat-square)

---

## Education

- 🎓 **M.Sc. in Data Science and Analytics**
- 🎧 **B.Eng. in Sound Engineering**
