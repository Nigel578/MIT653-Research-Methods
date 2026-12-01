# Literature Review

**Unit:** MIT653 Research Methods | **Week 3 Group Work**

**Group research topic:** Internet of Things (IoT) and Smart Cities: How Cyber Security can be used in Smart Transportation Systems

**Research focus:** Intrusion detection in IoT-based traffic management systems

**Group members:** <!-- ADD MEMBER NAMES / GITHUB USERNAMES HERE -->

---

## Step 1: Key Literature (Member 1)

1. Thamilarasu, G. and Chawla, S. (2019). *Towards Deep-Learning-Driven Intrusion Detection for the Internet of Things.* Sensors, 19(9), 1977. https://doi.org/10.3390/s19091977
2. Rajeh, W., Aborokbah, M., Manimurugan, S., Albalawi, U., Aljuhani, A., Younes, O. S. A. and Periyasami, K. (2025). *Improved smart city security using a deep maxout network-based intrusion detection system with walrus optimization.* PeerJ Computer Science, 11, e2743. https://doi.org/10.7717/peerj-cs.2743
3. Tariq, U. and Ahanger, T. A. (2025). *Employing SAE-GRU deep learning for scalable botnet detection in smart city infrastructure.* PeerJ Computer Science, 11, e2869. https://doi.org/10.7717/peerj-cs.2869

## Step 1: Key Literature (Member 2)

<!-- Second group member: add your three papers here in the same format -->

---

## Step 3: Summary of Key Insights (Member 1)

| # | Paper | Type / Year | Method | Key findings | Research gap | Contribution to our topic |
|---|-------|-------------|--------|--------------|--------------|---------------------------|
| 1 | Thamilarasu & Chawla, *Towards Deep-Learning-Driven Intrusion Detection for the IoT* | Foundational, 2019 | Anomaly-based IDS using a deep learning algorithm, independent of IoT protocol and network structure | Detects malicious IoT traffic in near real time without prior knowledge of threats; experiments show real intrusions are detected effectively | Built for IoT in general, not for transportation; does not cover newer datasets or edge-device limits | Gives the basic idea of deep learning + anomaly detection for protecting IoT networks |
| 2 | Rajeh et al., *Improved smart city security using a deep maxout network-based IDS with walrus optimization* | Recent advancement, 2025 | Recursive feature elimination + Deep Maxout Network tuned by Walrus Optimization; CIC-IDS-2018, CIC-DDoS-2019 and real Raspberry Pi data from a public transport network (Tabuk, Saudi Arabia) | About 98.06% accuracy, 98.50% detection rate, 98.81% precision, 98.24% specificity, 98.57% F1-score | Public datasets not clearly IoT/smart-city specific; delay and energy use not reported in detail; mainly DDoS attacks | Closest paper to our question: a working IDS for smart public transport that stays light for small devices |
| 3 | Tariq & Ahanger, *Employing SAE-GRU deep learning for scalable botnet detection in smart city infrastructure* | Key challenges (scalability, efficiency), 2025 | Stacked Autoencoder + GRU hybrid; pruning, weight quantization, truncated backpropagation; tested in an emulated smart city network | Scalable, resource-efficient botnet detection with low delay; resilient to new (zero-day) attacks | Tested in an emulation, not a live transport system; botnet focus; adaptive security left as future work | Shows how to make deep learning detection fast and light for networks with many small IoT devices |

## Common Themes Across the Papers

| Theme | Paper 1 | Paper 2 | Paper 3 |
|-------|:------:|:------:|:------:|
| Deep learning for intrusion detection | Yes | Yes | Yes |
| Lightweight / resource-friendly design | Partly | Yes | Yes |
| Real-time detection | Yes | Yes | Yes |
| Smart city / transportation context | General IoT | Yes (public transport) | Yes (smart city) |
| Gap: no live transport data, delay/energy not reported, unknown attacks | Yes | Yes | Yes |

---

## Step 4: Literature Map

```mermaid
flowchart TD
    T["Intrusion detection for IoT-based smart transportation systems"]

    T --> A["Theme 1: Deep learning for IDS"]
    T --> B["Theme 2: Lightweight, resource-friendly design"]
    T --> C["Theme 3: Real-time detection"]
    T --> D["Theme 4: Smart city and transport context"]
    T --> E["Theme 5: Common gaps"]

    A --> P1["Paper 1: Thamilarasu and Chawla (2019)"]
    A --> P2["Paper 2: Rajeh et al. (2025)"]
    A --> P3["Paper 3: Tariq and Ahanger (2025)"]

    B --> P2
    B --> P3

    C --> P1
    C --> P2
    C --> P3

    D --> P2
    D --> P3

    E --> G["Research gap: IDS tested on real transport data with low delay and energy use, and able to catch new attacks"]
    P1 -.-> E
    P2 -.-> E
    P3 -.-> E
```

(Member 2 can add their themes and papers to the same map.)
