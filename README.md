# 🧠 Ocular-Path  
**Turning eligible public screens into windows for neurological health**

---

## 📌 Overview

**Ocular-Path** is a privacy-preserving, edge-AI–based neurological **screening SDK** designed to integrate into *eligible* public digital infrastructure such as select ATMs, Common Service Centres (CSCs), and government service kiosks.

The system passively analyzes **eye-movement patterns** during normal user interaction to identify **early neurological risk indicators** associated with neurodegenerative conditions like Parkinson’s disease and Alzheimer’s disease.

> ⚠️ **Important:**  
> Ocular-Path is a **screening system**, not a diagnostic tool.  
> Final medical diagnosis must always be performed by qualified healthcare professionals.

---

## 🎯 Problem Statement

Neurodegenerative diseases progress silently for years before visible symptoms emerge.

- Early neurological biomarkers exist but are:
  - Subtle
  - Often ignored
  - Not routinely screened
- Diagnosis typically occurs after irreversible neurological damage
- Specialized neurological screening is:
  - Expensive
  - Centralized
  - Inaccessible in many rural regions of India

As a result, millions miss the critical early-intervention window where treatment can slow disease progression.

---

## 💡 Core Idea

### Infrastructure-as-a-Diagnostic (Screening)

Instead of building new medical hardware, Ocular-Path leverages **existing public digital infrastructure** by embedding an AI-based screening SDK into devices that already have:

- Front-facing cameras  
- Display-based user interaction  
- On-device compute capability  

This approach enables **large-scale, low-cost, preventive neurological screening** without disrupting normal system usage.

---

## 🔬 Scientific Basis

Eye movements are directly controlled by the brain’s neural pathways, including:

- Basal ganglia  
- Brainstem  
- Frontal cortex  

Peer-reviewed neurological research shows that early neurodegeneration affects:

- Saccadic latency  
- Fixation stability  
- Inhibitory eye control  

These changes can appear **years before motor or cognitive symptoms**, making eye-movement analysis a promising non-invasive screening signal.

---

## ⚙️ How Ocular-Path Works

1. A user interacts normally with a public digital terminal  
2. The user explicitly opts in for neurological screening  
3. Eye movements are captured passively during UI events  
4. Edge AI extracts eye landmarks and motion vectors  
5. Raw video frames are discarded immediately  
6. Only anonymized motion coordinates are analyzed  
7. Screening trends are tracked across multiple sessions  
8. A screening alert is generated only if consistent anomalies persist  

**No medical tests.**  
**No behavioral tasks.**  
**No cloud dependency for screening.**

---

## 🧩 Hardware Eligibility & Constraints

Screening is activated **only when minimum technical conditions are met**:

- Camera frame rate ≥ **60 FPS**  
- Adequate frontal lighting  
- Stable camera alignment  
- Sufficient on-device compute capability  

If these conditions are not satisfied:

- Screening remains disabled  
- Core device functionality remains unaffected  

This ensures ethical, accurate, and responsible deployment.

---

## 🔐 Privacy, Ethics & Compliance

Privacy is foundational to Ocular-Path’s design:

- Explicit opt-in user consent  
- No facial recognition  
- No identity linkage  
- No biometric storage  
- No raw video retention  
- RAM-only video processing  
- Data minimization by default  

Designed to align with:

- **India Digital Personal Data Protection (DPDP) Act, 2023**  
- **CDSCO Class B Software as a Medical Device (SaMD) guidelines**

---

## 📊 Screening Strategy (Not Diagnosis)

- Ocular-Path does **not** provide medical diagnoses  
- The system generates **screening alerts only**  
- Alerts are issued only if anomalies:
  - Persist across **three or more sessions**
  - Occur within a defined temporal window  

This longitudinal approach reduces false positives caused by fatigue, stress, or temporary conditions.

---

## 🧠 Technical Stack (Proposed)

- **Computer Vision:** MediaPipe  
- **Edge AI Inference:** TensorFlow Lite  
- **Processing Model:** On-device, event-triggered  
- **Data Handling:** RAM-only video, anonymized motion vectors  
- **Optional Analytics:** Encrypted, aggregated statistics (disabled by default)

---

## 🌍 Social Impact & Scalability

- Zero cost to citizens  
- Language-independent  
- Literacy-independent  
- Suitable for rural and underserved regions  
- Leverages existing public infrastructure  

Even partial deployment can enable:

- Earlier neurological awareness  
- Timely medical consultation  
- Reduced long-term healthcare burden  
- Population-level preventive health insights (aggregate only)

---


