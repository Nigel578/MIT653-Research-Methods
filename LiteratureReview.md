# Literature Review Report (Draft – Week 5)

**Unit:** MIT653 Research Methods | **Trimester:** 3, 2026
**Topic:** IoT and Smart Cities: How Cyber Security Can Be Used in Smart Transportation Systems
**Group members:** Nigel Khan (Member 1), Abdul Rehman (Member 2)

**Keywords:** Internet of Things; smart transportation; intrusion detection; machine learning; federated learning; literature review.

---

## Abstract

The use of IoT devices in smart cities such as traffic signals, roadside units and connected vehicles exposes these transportation systems to many types of cyber threats. This report presents a review of 29 sources published between 2016 and 2026 on the use of intrusion detection to secure smart transport. Out of these 29 sources, 6 were studied in more detail. The review reveals four emerging trends: first, the use of machine learning and deep learning instead of statistical approaches; second, the use of larger IoT and vehicle datasets; third, the use of edge computing and federated learning; and fourth, issues with the explainability of machine learning algorithms. Studies on intrusion detection for smart transport generally report excellent accuracy, however many of these studies are based on simulations using small datasets. Real world transport datasets must be used to adequately validate these systems. Lightweight explainable models also need to be integrated in roadside units.

---

## 1. Introduction and Background

The operation of most services in a smart city depends on the Internet of Things (IoT). Transport services are major examples of services on which the public heavily relies. An example is traffic light control systems which use wireless communications to receive traffic data from road side sensors in order to control the lights [1]. Other examples include the use of vehicle to vehicle, infrastructure or other entity communication, commonly referred to as V2X [2]. Though these examples are beneficial in controlling the flow of traffic, they pose many potential cyber threats to the system. Attacks on traffic signals have also been on the rise [1]. There are more potential avenues of attack when using V2X communication [3]. Connected vehicles also increase attack surfaces [4].

Simple solutions such as rule based and encryption mechanisms provide inadequate protection against emerging, complex cyber-attacks [5]. An Intrusion Detection System (IDS) is therefore required to detect and raise an alarm on malicious traffic or activities on a system. Most recently, IDS systems have evolved to incorporate machine and deep learning technologies to help create normal traffic patterns [6], [7], [8].

This report on the topic "IoT and Smart Cities: How Cyber Security Can Be Used in Smart Transportation Systems" focuses on the use of IDSs to defend smart transportation infrastructure.

## 2. Purpose and Aims of the Literature Review

The purpose of this literature review is to find where things currently stand in research with regard to the use of intrusion detection in smart city based, IoT based transportation systems. It aims to:

- summarize methods and findings of chosen literature;
- determine and present existing and future trends and concerns;
- evaluate quality, validity, ethics and limitations of the papers; and
- present areas for further research.

The literature is evaluated using three questions:

- **RQ1:** What kinds of attacks and intrusion detection methods have been researched in smart transportation systems?
- **RQ2:** What methods of evaluation have been used and are they adequate?
- **RQ3:** What aspects have been overlooked or ignored?

## 3. Literature Review Process

- **Search expressions:** "intrusion detection" AND "intelligent transportation systems"; "IoT" AND "traffic signal" AND "cyber attack"; "V2X" AND "federated learning".
- **Databases:** IEEE Xplore, ScienceDirect, MDPI, the ACM Digital Library and arXiv.
- **Scope:** work on security and/or intrusion detection in IoT, traffic control and vehicle based systems, published between 2016 and 2026, with an emphasis on 2020 onward.
- **Selection criteria:** written in English; published by a reputable journal or publisher, or found on a reliable preprint server; and the study had to describe a method, conduct an experiment, compile a dataset or provide a structured literature review.

Title and abstract screening was done first, and the relevant papers were then read further. A final list of 29 papers (23 journal papers and 6 preprints) was compiled, of which 22 were published in 2022 or later. Each member of the team read in full and analysed 3 of these papers (Section 4.1) in terms of purpose, approach, data used, findings and limitations. The papers were then categorised into areas of concern and represented in a concept matrix (Section 4.2), a techniques list (Section 4.4) and a literature map (Section 4.3).

---

## 4. Main Body of the Report

### 4.1 Papers Reviewed in Detail

Papers P1 to P3 were read by Member 1 (Nigel Khan). Papers P4 to P6 were read by Member 2 (Abdul Rehman).

**P1 (Member 1): Thamilarasu and Chawla [9], 2019, experiment.** This was one of the first studies on deep learning based IDS for IoT. A deep neural network was used to identify and filter malicious traffic from regular IoT traffic using various protocols. On finding an intrusion, the system also implements a response. The design was verified using both a traffic simulator and trace logs.
- *Strength:* proactive capability.
- *Weakness:* needs labelled training data, and applies to general IoT environments, not transport specifically.

**P2 (Member 1): Rajeh et al. [10], 2025, experiment.** Developed an IDS for a smart public transport system in Tabuk, Saudi Arabia. They used recursive feature elimination along with a deep maxout network with walrus optimization. It was trained using CIC-IDS-2018 and CIC-DDoS-2019 and evaluated using data from a Raspberry Pi, achieving an accuracy of 98.06%.
- *Strength:* runs on low cost hardware and targets public transport.
- *Weakness:* a peer reviewer noted the datasets are not specific to smart cities or IoT.

**P3 (Member 1): Tariq and Ahanger [11], 2025, experiment.** Used a combination of a stacked autoencoder and a gated recurrent unit to extract features and identify botnets in a smart city's IoT network. It was evaluated using an emulated smart city.
- *Strength:* scalable with low delay, and can identify unseen attacks.
- *Weakness:* evaluated on an emulated smart city and only on botnets.

**P4 (Member 2): Gyamfi and Jurcut [12], 2022, review.** Reviewed various IoT network IDSs which used ML and multi-access edge computing (MEC). They listed use cases including smart transport.
- *Weakness:* no system was implemented.

**P5 (Member 2): Banaamah and Ahmad [13], 2022, experiment.** Compared the performance of CNN, LSTM and GRU in the detection of IoT network intrusions using a standard dataset.
- *Strength:* allows easy comparison of methods.
- *Weakness:* only evaluated on one dataset, with no consideration of traffic in the transport network.

**P6 (Member 2): Al-Matarneh and Al-Hameli [14], 2026, systematic review.** Reviewed 118 papers on the use of ML and DL for intrusion detection in IoT. Real-time constraints and performance trade-offs with feature selection are discussed.
- *Strength:* structured review approach.
- *Weakness:* not validated on any system, focuses on IoT, and omitted articles that used blockchain, fog computing or supercomputing.

### 4.2 Concept Matrix

Each paper is marked Yes (main focus), Partly (some focus) or No (no focus) for five concepts. *Threats* = analysis of attacks; *ML/DL* = machine or deep learning; *Data* = datasets and testing; *FL/Edge* = federated learning and edge computing; *Adv./XAI* = adversarial robustness and explainable AI.

- **P1 Thamilarasu and Chawla [9]:** Threats Yes; ML/DL Yes; Data Partly; FL/Edge No; Adv./XAI No.
- **P2 Rajeh et al. [10]:** Threats Partly; ML/DL Yes; Data Yes; FL/Edge Partly; Adv./XAI No.
- **P3 Tariq and Ahanger [11]:** Threats Yes; ML/DL Yes; Data Yes; FL/Edge Partly; Adv./XAI No.
- **P4 Gyamfi and Jurcut [12]:** Threats Yes; ML/DL Yes; Data Yes; FL/Edge Yes; Adv./XAI No.
- **P5 Banaamah and Ahmad [13]:** Threats Partly; ML/DL Yes; Data Yes; FL/Edge No; Adv./XAI No.
- **P6 Al-Matarneh and Al-Hameli [14]:** Threats Yes; ML/DL Yes; Data Partly; FL/Edge Partly; Adv./XAI No.

All six core papers use ML/DL, but none of them covers robustness or explainability.

### 4.3 Literature Map

Figure 1 shows a categorised view of the 29 sources. The "reviews and learning-based detection" themes contain the most sources, while "robustness and explainability" contains the least.

```mermaid
graph TD
  A["Intrusion detection for smart transport"] --> T1["1 Threat analysis<br/>refs 1, 3, 4, 5, 11, 17, 18"]
  A --> T2["2 Learning-based detection<br/>refs 1, 9, 10, 11, 13, 15, 19, 20"]
  A --> T3["3 Surveys and reviews<br/>refs 6, 7, 8, 12, 14, 21, 22, 23"]
  A --> T4["4 Datasets and evaluation<br/>refs 2, 5, 17, 18, 24, 25"]
  A --> T5["5 Edge, FL and lightweight design<br/>refs 5, 10, 12, 14, 16, 26"]
  A --> T6["6 Robustness and explainability<br/>refs 5, 27, 28, 29"]
  T1 --> G["Research gap: real transport data, adaptive attackers, lightweight and explainable detectors"]
  T2 --> G
  T3 --> G
  T4 --> G
  T5 --> G
  T6 --> G
```

### 4.4 Technologies and Techniques Used

Three categories of approach can be identified:

- **Deep learning models** such as DNN, CNN, LSTM and GRU are used to analyse traffic patterns.
- **Hybrid architectures** are used to reduce computation overhead, and can include recursive feature elimination, stacked autoencoders and walrus optimization.
- **Distributed lightweight schemes** are implemented using edge computing, federated learning and lightweight transformers.

Techniques, data and results of the selected studies:

- **P1 [9]:** deep neural network; real traces and simulation; detects real intrusions.
- **P2 [10]:** RFE + deep maxout + walrus optimization; CIC datasets and Raspberry Pi; 98.06% accuracy.
- **P3 [11]:** stacked autoencoder + GRU; emulated smart city; scalable, low delay.
- **P4 [12]:** MEC-based IDS with ML; dataset review; framework only.
- **P5 [13]:** CNN, LSTM, GRU; one IoT dataset; models compared.
- **P6 [14]:** ML/DL with feature selection; 118 reviewed papers; cost, energy and real-time limits.
- **Chowdhury et al. [1]:** evidence theory and entropy; SUMO and real traffic records; 79.3% accuracy.
- **Song et al. [15]:** deep convolutional network; real vehicle CAN data; tested on real data.
- **Devika et al. [16]:** federated lightweight transformer; CAN bus data; 0.40 MB model.

Only two studies [1], [10] test their approaches using traffic or transport data from road transport infrastructure.



---
## Earlier Work (Week 3 and Week 4)

# Literature Review

**Unit:** MIT653 Research Methods | **Week 3 Group Work**

**Group research topic:** Internet of Things (IoT) and Smart Cities: How Cyber Security can be used in Smart Transportation Systems

**Research focus:** Intrusion detection in IoT-based traffic management systems

**Group members:** Nigel khan and abdul rehman

---

## Key Literature (Member 1)

1. Thamilarasu, G. and Chawla, S. (2019). *Towards Deep-Learning-Driven Intrusion Detection for the Internet of Things.* Sensors, 19(9), 1977. https://doi.org/10.3390/s19091977
2. Rajeh, W., Aborokbah, M., Manimurugan, S., Albalawi, U., Aljuhani, A., Younes, O. S. A. and Periyasami, K. (2025). *Improved smart city security using a deep maxout network-based intrusion detection system with walrus optimization.* PeerJ Computer Science, 11, e2743. https://doi.org/10.7717/peerj-cs.2743
3. Tariq, U. and Ahanger, T. A. (2025). *Employing SAE-GRU deep learning for scalable botnet detection in smart city infrastructure.* PeerJ Computer Science, 11, e2869. https://doi.org/10.7717/peerj-cs.2869

## Key Literature (Member 2)
Gyamfi, E. and Jurcut, A. (2022). Intrusion Detection in Internet of Things Systems: A Review on Design Approaches Leveraging Multi-Access Edge Computing, Machine Learning, and Datasets. Sensors, 22(10), 3744. https://doi.org/10.3390/s22103744
Banaamah, A. M. and Ahmad, I. (2022). Intrusion Detection in IoT Using Deep Learning. Sensors, 22(21), 8417. https://doi.org/10.3390/s22218417
Al-Matarneh, F. M. and Al-Hameli, B. A. (2026). Optimization-driven machine learning intrusion detection systems for resource-constrained Internet of Things challenges: a systematic review and future directions. PeerJ Computer Science. https://doi.org/10.7717/peerj-cs.4048

## Summary of Key Insights (Member 1)

| # | Paper | Type / Year | Method | Key findings | Research gap | Contribution to our topic |
|---|-------|-------------|--------|--------------|--------------|---------------------------|
| 1 | Thamilarasu & Chawla, *Towards Deep-Learning-Driven Intrusion Detection for the IoT* | Foundational, 2019 | Anomaly-based IDS using a deep learning algorithm, independent of IoT protocol and network structure | Detects malicious IoT traffic in near real time without prior knowledge of threats; experiments show real intrusions are detected effectively | Built for IoT in general, not for transportation; does not cover newer datasets or edge-device limits | Gives the basic idea of deep learning + anomaly detection for protecting IoT networks |
| 2 | Rajeh et al., *Improved smart city security using a deep maxout network-based IDS with walrus optimization* | Recent advancement, 2025 | Recursive feature elimination + Deep Maxout Network tuned by Walrus Optimization; CIC-IDS-2018, CIC-DDoS-2019 and real Raspberry Pi data from a public transport network (Tabuk, Saudi Arabia) | About 98.06% accuracy, 98.50% detection rate, 98.81% precision, 98.24% specificity, 98.57% F1-score | Public datasets not clearly IoT/smart-city specific; delay and energy use not reported in detail; mainly DDoS attacks | Closest paper to our question: a working IDS for smart public transport that stays light for small devices |
| 3 | Tariq & Ahanger, *Employing SAE-GRU deep learning for scalable botnet detection in smart city infrastructure* | Key challenges (scalability, efficiency), 2025 | Stacked Autoencoder + GRU hybrid; pruning, weight quantization, truncated backpropagation; tested in an emulated smart city network | Scalable, resource-efficient botnet detection with low delay; resilient to new (zero-day) attacks | Tested in an emulation, not a live transport system; botnet focus; adaptive security left as future work | Shows how to make deep learning detection fast and light for networks with many small IoT devices |
| 4 | Gyamfi & Jurcut, Intrusion Detection in IoT Systems: A Review on Design Approaches Leveraging MEC, ML, and Datasets | Foundational review, 2022 | Review of network intrusion detection systems and security practices for IoT, based on multi-access edge computing and machine learning; reviews datasets and metrics | Gives an overview of IoT NIDS approaches, datasets and metrics, and proposes a security framework for resource-constrained IoT using edge computing | A review and framework, not a tested system; not focused on traffic management | Background, datasets and the edge-based design idea for our topic | | 5 | Banaamah & Ahmad, Intrusion Detection in IoT Using Deep Learning | Experimental comparison, 2022 | CNN, LSTM and GRU models evaluated on a standard IoT intrusion dataset and compared with existing approaches | Compares the deep learning methods and identifies the best one for IoT intrusion detection | Single benchmark dataset; no transportation traffic; device limits not covered | Helps choose and justify the model for the detection part of our research | 
| 6 | Al-Matarneh & Al-Hameli, Optimization-driven ML IDS for resource-constrained IoT: a systematic review | Recent challenges review, 2026 | Systematic review of 118 articles on ML/DL intrusion detection with optimization algorithms for feature selection | Detection is strong, but deployment is limited by computing load, energy use and real-time needs | General IoT, not smart transportation; no system tested by the authors | Shows the main challenges and future directions our research question should keep in mind |
## Common Themes Across the Papers
 
| Theme | Paper 1 | Paper 2 | Paper 3 | Paper 4 | Paper 5 | Paper 6 |
|-------|:---:|:---:|:---:|:---:|:---:|:---:|
| Deep learning / ML for intrusion detection | Yes | Yes | Yes | Yes | Yes | Yes |
| Lightweight / resource-friendly design | Partly | Yes | Yes | Yes (edge) | No | Yes |
| Real-time detection | Yes | Yes | Yes | Partly | No | Yes |
| Smart city / transportation context | General IoT | Yes | Yes | Mentioned | No | General IoT |
| Datasets and evaluation | No | Yes | No | Yes | Yes | Partly |
| Gap: no live transport data, delay/energy not reported, unknown attacks | Yes | Yes | Yes | Yes | Yes | Yes |
 
---

## Literature Map

```mermaid
flowchart TD
    T["Intrusion detection for IoT-based smart transportation systems"]
 
    T --> A["Theme 1: Deep learning / ML for IDS"]
    T --> B["Theme 2: Lightweight, resource-friendly design"]
    T --> C["Theme 3: Real-time detection"]
    T --> D["Theme 4: Smart city and transport context"]
    T --> F["Theme 5: Datasets, evaluation and edge deployment"]
    T --> E["Theme 6: Common gaps"]
 
    A --> P1["Thamilarasu and Chawla (2019)"]
    A --> P2["Rajeh et al. (2025)"]
    A --> P3["Tariq and Ahanger (2025)"]
    A --> P5["Banaamah and Ahmad (2022)"]
    A --> P4["Gyamfi and Jurcut (2022)"]
    A --> P6["Al-Matarneh and Al-Hameli (2026)"]
 
    B --> P2
    B --> P3
    B --> P4
    B --> P6
 
    C --> P1
    C --> P2
    C --> P3
    C --> P6
 
    D --> P2
    D --> P3
 
    F --> P4
    F --> P5
    F --> P2
 
    E --> G["Research gap: IDS tested on real transport data with low delay and energy use, and able to catch new attacks"]
    P1 -.-> E
    P2 -.-> E
    P3 -.-> E
    P4 -.-> E
    P5 -.-> E
    P6 -.-> E
```
 
