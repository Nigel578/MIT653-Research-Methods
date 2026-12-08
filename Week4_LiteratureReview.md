# Literature Review: Internet of Things (IoT) and Smart Cities: How Cyber Security can be used in Smart Transportation Systems

**Course:** MIT653 Research Methods  
**Group members:** Nigel Khan, Abdul Rehman  
**Focus of the review:** intrusion detection in IoT-based smart transportation systems  
**Research question:** How well can machine learning and deep learning based intrusion detection systems protect IoT-based smart transportation systems from cyber attacks?

## 1. Introduction

Smart cities use the Internet of Things (IoT) to make daily life easier. Traffic lights, road sensors, cameras, buses and connected vehicles all send data to each other, and this is what we call a smart transportation system. It saves time and fuel and makes roads safer. But every connected device is also a door that an attacker can try to open.

If someone attacks a smart transport system, the result is not only lost data. Traffic signals can be disturbed, vehicle messages can be faked and public transport can stop working. Normal security tools like firewalls are not enough, because IoT devices are small, many and very different from each other.

An intrusion detection system (IDS) watches the network traffic and raises an alert when something looks like an attack. In the last few years, researchers have started to use machine learning and deep learning to make these systems smarter [1], [5], [8]. This literature review looks at this research for our group topic: Internet of Things (IoT) and Smart Cities: How Cyber Security can be used in Smart Transportation Systems. We narrowed the topic to intrusion detection in IoT-based smart transportation systems, and our research question is: How well can machine learning and deep learning based intrusion detection systems protect IoT-based smart transportation systems from cyber attacks?

## 2. Purpose and Aims of the Literature Review

The purpose of this literature review is to find out what is already known about protecting smart transportation systems with intrusion detection, and where the research is still weak. The aims are:

- To explain the main types of intrusion detection systems used for IoT and smart transportation.
- To compare the machine learning and deep learning techniques used in the selected papers [1]-[10].
- To find common themes, key findings and the datasets and methods used.
- To find research gaps and unresolved problems, such as limited device resources, lack of explainability and the use of benchmark data only.
- To show how the papers help us answer our research question.

## 3. Literature Review Process

### 3.1 Key words

- **Core words:** intrusion detection system (IDS), IoT security, smart transportation, intelligent transportation system (ITS), smart city
- **Technique words:** deep learning, machine learning, anomaly detection, explainable AI (XAI), edge computing
- **Extra words:** Internet of Vehicles (IoV), VANET, botnet, DDoS, resource-constrained devices

**Search strings used:**

- `("intrusion detection" OR IDS) AND ("Internet of Things" OR IoT) AND ("smart transportation" OR "intelligent transportation" OR "smart city")`
- `("intrusion detection") AND ("deep learning" OR "machine learning") AND IoT`
- `("intrusion detection") AND IoT AND ("edge computing" OR "resource-constrained")`
- `("explainable AI" OR XAI) AND "intrusion detection" AND (transportation OR "Internet of Vehicles")`

### 3.2 Types of sources and databases

- **Journal articles:** the main source, since they are peer reviewed (for example Sensors, PeerJ Computer Science, IEEE Transactions on Intelligent Transportation Systems).
- **Conference papers:** used when they give new results on IDS or IoT security.
- **Review and survey papers:** used for background, datasets and the list of existing methods.

**Databases:**

- **Google Scholar** to search widely and find the papers quickly.
- **IEEE Xplore** for transport and networking papers.
- **ScienceDirect** for journal articles on security and computing.
- **MDPI and PeerJ Computer Science** as open-access sources, where several selected papers were published.

### 3.3 Inclusion and exclusion criteria

**Included:**

- Peer-reviewed journal articles, conference papers and review (survey) papers.
- Published between 2019 and 2026, so the techniques are up to date.
- Written in English with the full text available.
- About intrusion detection for IoT, smart cities or intelligent transportation.
- Uses or reviews machine learning or deep learning, and clearly explains the method and results.

**Excluded:**

- Blogs, news, company pages and papers that are not peer reviewed.
- Papers older than 2019 or with no full text.
- Papers about general network security with no IoT link.
- Duplicate papers and papers with no clear method or results.

### 3.4 Steps followed

- **Step 1 - Define the topic and question.** We started from our group topic and narrowed it to intrusion detection in IoT-based smart transportation. We wrote one main research question (see Introduction).
- **Step 2 - Choose keywords.** We listed core words, technique words and extra words (Task 1), and joined them with AND / OR to make four search strings.
- **Step 3 - Search the databases.** We searched Google Scholar, IEEE Xplore and ScienceDirect, and also checked the open-access journals MDPI (Sensors, Future Internet) and PeerJ Computer Science.
- **Step 4 - Screen with the inclusion criteria.** We read titles and abstracts first, removed the papers that did not match, and then read the full text of the remaining ones.
- **Step 5 - Select 10 papers.** Each member first picked 3 papers in Week 3 (Member 1: [1]-[3], Member 2: [4]-[6]). This week the group extended the search and added 4 more papers ([7]-[10]).
- **Step 6 - Analyse the papers.** For every paper we noted the method, dataset, key findings, limits and how it helps our question. We then tagged each paper with themes.
- **Step 7 - Build the concept matrix and literature map.** The themes were put in a concept matrix (papers against themes) and then drawn as a literature map with citations.

## 4. Analysis of the 10 Selected Papers

### [1] Thamilarasu & Chawla (2019)

- **What it does:** builds an anomaly-based intrusion detection system for IoT using deep learning. It looks for malicious traffic and offers detection as a service that works across different IoT protocols.
- **Method:** a monitoring part watches the network traffic and a deep learning model checks it for anything unusual. The authors tested it as a proof of concept on real-time network traffic.
- **Key finding:** the authors report that the system can detect real-world intrusions effectively.
- **Gap:** earlier IoT work was mostly rule-based, and this paper is a general IoT study, not a smart transport one.
- **How it helps us:** it gives us the basic idea that deep learning can replace fixed rules in IoT intrusion detection. This is the starting point of our research question.

### [2] Rajeh et al. (2025)

- **What it does:** proposes an intrusion detection model for smart public transport inside a smart city, using a Deep Maxout Network with Walrus Optimization (DMN-WO).
- **Method:** features are selected first (recursive feature elimination) so the model stays light, and the system is built on Raspberry Pi devices to show it can run on small hardware.
- **Key finding:** the authors report high accuracy in detecting cyber threats while keeping the system resource efficient.
- **Gap:** it is a first step. The authors say it lays groundwork for more refinement and real-world deployment.
- **How it helps us:** it is the closest paper to our topic, because it directly protects public transport with a light IDS.

### [3] Tariq & Ahanger (2025)

- **What it does:** introduces SAE-GRU, a hybrid model made of a Stacked Autoencoder and a Gated Recurrent Unit, to detect botnet attacks in smart city IoT networks.
- **Method:** the autoencoder reduces and cleans the features and the GRU learns how traffic changes over time. The model was tested in an emulated smart city network with different IoT devices and protocols.
- **Key finding:** the authors say the model keeps accuracy while lowering computing cost, which makes it scalable.
- **Gap:** the testbed is an emulation, not a real city, and it focuses on botnets only.
- **How it helps us:** it shows how smart city IoT traffic can be tested in a realistic setup and why a light model matters.

### [4] Gyamfi & Jurcut (2022)

- **What it does:** reviews network intrusion detection systems for IoT that use Multi-access Edge Computing (MEC) and machine learning.
- **Method:** a literature review. It compares ML approaches, public datasets, evaluation metrics and deployment strategies, and then proposes a NIDS framework that uses MEC.
- **Key finding:** moving heavy detection work from small IoT devices to the edge helps with their limited resources.
- **Gap:** the framework is proposed from the review and smart transportation is only mentioned as one application area.
- **How it helps us:** it gives the background on IDS types and datasets, and explains why edge computing matters for transport devices.

### [5] Banaamah & Ahmad (2022)

- **What it does:** compares deep learning methods for intrusion detection in IoT to find the most accurate one.
- **Method:** CNN, LSTM and GRU based models were built and tested on the Bot-IoT dataset, then compared with existing methods.
- **Key finding:** the authors report very high accuracy, about 99.8% on Bot-IoT, for the best method.
- **Gap:** it uses one standard dataset, so the results may not hold on real transport traffic.
- **How it helps us:** it is a clear example of comparing DL models, which helps us explain the main techniques in our review.

### [6] Al-Matarneh & Al-Hameli (2026)

- **What it does:** a systematic review of ML and DL intrusion detection for IoT devices that have limited resources, with a focus on optimization algorithms for feature selection.
- **Method:** peer-reviewed papers were searched in IEEE Xplore, Scopus and Web of Science and 118 high-quality articles were finally selected and analysed.
- **Key finding:** the review looks at accuracy, interpretability, energy use and real-time use on edge devices. It shows that practical deployment is still limited by computing cost, energy and real-time needs.
- **Gap:** the authors point to the need for lighter and more practical IDS designs.
- **How it helps us:** it supports our theme on limited resources and also shows a good way to run a systematic search.

### [7] Wazid et al. (2025)

- **What it does:** proposes SDLMA-IITS, an explainable deep learning method to detect malware attacks in IoT-enabled intelligent transportation systems.
- **Method:** explainable AI (XAI) is used with deep learning, then the scheme is checked with a security analysis, compared with similar schemes and tested in a practical implementation.
- **Key finding:** the authors show that the scheme improves the security of IoT-enabled transport systems and devices.
- **Gap:** it focuses on malware, not on every kind of intrusion.
- **How it helps us:** it links our topic directly to intelligent transportation and shows why explaining the detection result matters.

### [8] Ekpo et al. (2026)

- **What it does:** proposes a hybrid framework (CNN + LSTM + attention) for intrusion detection across smart mobility networks.
- **Method:** CNN picks spatial features, LSTM learns time patterns and attention gives more weight to important features. It was tested on six datasets: VeReMi Extension, CICIoV2024, Edge-IIoTset, UNSW-NB15, Car Hacking and 5G-NIDD.
- **Key finding:** accuracy above 98% on every dataset, mean F1 score of 98.94%, and about 4.96 ms per sample with a small model (about 3.72 MB). The authors also warn that some perfect scores come from attacks that are easy to separate.
- **Gap:** the authors say earlier IDS work looked at single parts of smart mobility only. This paper is still tested on benchmark datasets, not live roads.
- **How it helps us:** it covers the whole smart transport system and shows both strong results and the need to read perfect scores carefully.

### [9] Oseni et al. (2023)

- **What it does:** proposes an explainable deep learning intrusion detection framework for IoT-enabled transportation networks.
- **Method:** it uses the SHAP method to explain the decisions of the deep learning IDS to the experts who depend on them.
- **Key finding:** explanations make the IDS more transparent and the network more cyber-resilient.
- **Gap:** accuracy alone is not enough in safety-critical transport systems, and explainability is still rarely studied.
- **How it helps us:** it supports our explainability theme and shows why trust matters when the system protects vehicles and roads.

### [10] Wahab et al. (2025)

- **What it does:** builds a multi-class intrusion detection system for DDoS attacks in IoT networks using deep learning (CNN and Transformer models).
- **Method:** Min-Max normalization and SMOTE are used to fix the class imbalance problem, and the models are tested on the CIC-IoT-2023 dataset for binary, 3-class and 12-class tasks. A realistic IoT smart environment is used to show practical use.
- **Key finding:** the deep learning models work well for multi-class DDoS detection after the imbalance is handled.
- **Gap:** it focuses on DDoS only and not on transport systems.
- **How it helps us:** it shows how to deal with imbalanced attack data, which is a common problem in IDS datasets.

### 4.1 Common themes

- **Deep learning is the main technique.** Eight of the ten papers build a deep learning model, such as CNN, LSTM, GRU, autoencoders, Transformers or hybrids of these [1], [2], [3], [5], [7], [8], [9], [10].
- **Smart transport needs special attention.** Only five papers target smart cities or transport directly [2], [3], [7], [8], [9]. The others are general IoT studies.
- **IoT devices have limited resources.** Light models, feature selection and edge computing are used to save memory, energy and time [2], [3], [4], [6], [8].
- **Explainability is growing but rare.** Papers [7] and [9] use explainable AI, and [6] discusses interpretability. This matters because transport systems are safety-critical.
- **Results depend on the dataset.** Most papers use benchmark datasets and class imbalance is a known problem [1], [3], [4], [5], [8], [10].

### 4.2 Methods, data and key findings

- **Methods used:** CNN, LSTM, GRU, stacked autoencoders, maxout networks, Transformers and hybrid CNN-LSTM-attention models. Feature selection and optimization (RFE, walrus optimization) and SMOTE for imbalance were also used.
- **Data and testing:** public datasets such as Bot-IoT, CIC-IoT-2023, VeReMi Extension, CICIoV2024, Edge-IIoTset, UNSW-NB15, Car Hacking and 5G-NIDD, plus emulated smart city networks, Raspberry Pi hardware and real-time network traffic.
- **Key findings:** most deep learning IDS reach very high accuracy (above 98% in [8], about 99.8% in [5]). Light models can still run on small devices [2], [3], [8]. Explainable methods improve trust [7], [9].

### 4.3 Research gaps and unresolved issues

- Most papers are tested on benchmark datasets or emulations, not on live smart transport networks [3], [5], [8], [10].
- Earlier IDS work often covers only one part of the system (vehicles, roadside units or cloud), not the whole transport ecosystem [8].
- High accuracy models can be too heavy for small IoT devices, so the balance between accuracy and cost is still open [2], [3], [6].
- Explainability is rarely studied for transport IDS, although decisions can affect safety [7], [9].
- Perfect scores on some datasets may be because the attacks are easy to separate, so results need careful reading [8].
- Some papers focus on one attack type only (botnet, malware or DDoS), so new and mixed attacks need more study [3], [7], [10].

### 4.4 How the papers help answer the research question

Together, the ten papers show that machine learning and deep learning IDS can detect attacks in IoT-based smart transportation with high reported accuracy, which gives a positive first answer to our research question. They also show that the answer is not complete yet: the systems must be light, explainable and tested in real transport networks.

## 5. Proposed Structure (Outline) of the Literature Review

- **1. Introduction** - Why smart transport needs security, the group topic and the research question.
- **2. Purpose and Aims** - What the review wants to find out.
- **3. Literature Review Process** - Keywords, databases, inclusion criteria and how the papers were analysed.
- **4. Main body (organised by theme)**
  - 4.1 Background: IoT security and types of IDS (signature, anomaly) - [4], [6]
  - 4.2 Deep learning models for attack detection - [1], [2], [3], [5], [7], [8], [9], [10]
  - 4.3 IDS for smart transport and smart cities - [2], [3], [7], [8], [9]
  - 4.4 Edge computing and limited resources - [2], [3], [4], [6], [8]
  - 4.5 Explainability and trust - [6], [7], [9]
  - 4.6 Datasets, class imbalance and evaluation - [1], [3], [4], [5], [8], [10]
- **5. Research gaps and unresolved issues** - What is still missing across the papers.
- **6. Conclusion** - Short answer to the research question and ideas for future work.
- **7. References** - IEEE style, including all 10 papers.

## 6. Concept Matrix

| Ref | Paper | Deep learning model | Smart transport / city | Edge and limited resources | Explainability | Datasets and evaluation | Review paper |
|---|---|---|---|---|---|---|---|
| 1 | Thamilarasu & Chawla (2019) | Yes | - | - | - | Yes | - |
| 2 | Rajeh et al. (2025) | Yes | Yes | Yes | - | - | - |
| 3 | Tariq & Ahanger (2025) | Yes | Yes | Yes | - | Yes | - |
| 4 | Gyamfi & Jurcut (2022) | - | - | Yes | - | Yes | Yes |
| 5 | Banaamah & Ahmad (2022) | Yes | - | - | - | Yes | - |
| 6 | Al-Matarneh & Al-Hameli (2026) | - | - | Yes | Yes | - | Yes |
| 7 | Wazid et al. (2025) | Yes | Yes | - | Yes | - | - |
| 8 | Ekpo et al. (2026) | Yes | Yes | Yes | - | Yes | - |
| 9 | Oseni et al. (2023) | Yes | Yes | - | Yes | - | - |
| 10 | Wahab et al. (2025) | Yes | - | - | - | Yes | - |

## 7. Literature Map

```mermaid
graph LR
  R["Intrusion Detection for IoT-based Smart Transportation"]
  R --> T0["Deep learning models for attack detection"]
  T0 --> P0["Papers: [1], [2], [3], [5], [7], [8], [9], [10]"]
  R --> T1["Smart transport and smart city focus"]
  T1 --> P1["Papers: [2], [3], [7], [8], [9]"]
  R --> T2["Edge computing and limited resources"]
  T2 --> P2["Papers: [2], [3], [4], [6], [8]"]
  R --> T3["Explainability and trust"]
  T3 --> P3["Papers: [6], [7], [9]"]
  R --> T4["Datasets and evaluation"]
  T4 --> P4["Papers: [1], [3], [4], [5], [8], [10]"]
```

## 8. Conclusion

Deep learning based intrusion detection is a strong way to protect smart transportation, but real-world testing, light design and explainability are still open problems.

## References

[1] G. Thamilarasu and S. Chawla, "Towards deep-learning-driven intrusion detection for the Internet of Things," Sensors, vol. 19, no. 9, p. 1977, Apr. 2019, doi: 10.3390/s19091977.

[2] W. Rajeh, M. Aborokbah, S. Manimurugan, U. Albalawi, A. Aljuhani, O. S. A. Younes, and K. Periyasami, "Improved smart city security using a deep maxout network-based intrusion detection system with walrus optimization," PeerJ Comput. Sci., vol. 11, p. e2743, Mar. 2025, doi: 10.7717/peerj-cs.2743.

[3] U. Tariq and T. A. Ahanger, "Employing SAE-GRU deep learning for scalable botnet detection in smart city infrastructure," PeerJ Comput. Sci., vol. 11, p. e2869, Apr. 2025, doi: 10.7717/peerj-cs.2869.

[4] E. Gyamfi and A. Jurcut, "Intrusion detection in Internet of Things systems: A review on design approaches leveraging multi-access edge computing, machine learning, and datasets," Sensors, vol. 22, no. 10, p. 3744, May 2022, doi: 10.3390/s22103744.

[5] A. M. Banaamah and I. Ahmad, "Intrusion detection in IoT using deep learning," Sensors, vol. 22, no. 21, p. 8417, Nov. 2022, doi: 10.3390/s22218417.

[6] F. M. Al-Matarneh and B. A. Al-Hameli, "Optimization-driven machine learning intrusion detection systems for resource-constrained Internet of Things challenges: A systematic review and future directions," PeerJ Comput. Sci., p. e4048, 2026, doi: 10.7717/peerj-cs.4048.

[7] M. Wazid, J. Singh, C. Pandey, R. S. Sherratt, A. K. Das, D. Giri, and Y. Park, "Explainable deep learning-enabled malware attack detection for IoT-enabled intelligent transportation systems," IEEE Trans. Intell. Transp. Syst., vol. 26, no. 5, pp. 7231-7244, 2025, doi: 10.1109/TITS.2025.3525505.

[8] O. Ekpo, V. Casola, A. De Benedictis, P. Asuquo, and B. Agbor, "A hybrid CNN-LSTM-attention framework for intrusion detection in smart mobility networks," Future Internet, vol. 18, no. 4, p. 210, Apr. 2026, doi: 10.3390/fi18040210.

[9] A. Oseni, N. Moustafa, G. Creech, N. Sohrabi, A. Strelzoff, Z. Tari, and I. Linkov, "An explainable deep learning framework for resilient intrusion detection in IoT-enabled transportation networks," IEEE Trans. Intell. Transp. Syst., vol. 24, no. 1, pp. 1000-1014, Jan. 2023, doi: 10.1109/TITS.2022.3188671.

[10] S. A. Wahab, S. Sultana, N. Tariq, M. Mujahid, J. A. Khan, and A. Mylonas, "A multi-class intrusion detection system for DDoS attacks in IoT networks using deep learning and transformers," Sensors, vol. 25, no. 15, p. 4845, Aug. 2025, doi: 10.3390/s25154845.
