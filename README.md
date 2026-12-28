<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=22&pause=1200&color=2EA043&center=true&vCenter=true&width=640&lines=Hi%2C+I'm+Rodgers+%F0%9F%91%8B;Visiting+Professor+%40+Tongmyong+University%2C+Busan;Networks+%E2%80%A2+Cryptography+%E2%80%A2+Blockchain;Teaching+machines+to+talk+securely+%F0%9F%94%90" alt="Typing intro" />

<p>
  <a href="https://www.linkedin.com/in/rodgers-agil-jato-msc-767628213"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
  <a href="mailto:rodgersochieng6@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" /></a>
  <a href="https://www.tu.ac.kr"><img src="https://img.shields.io/badge/Tongmyong_University-003876?style=for-the-badge&logo=googlescholar&logoColor=white" /></a>
</p>

</div>

---

### `$ whoami`

I teach and build at the intersection of **networks, cybersecurity, cryptography, blockchain and AI**.
Currently a **Visiting Professor** in the Department of AI & Computer Engineering at Tongmyong University (Busan, Korea), an Assistant Lecturer at Africa International University (Nairobi, Kenya), and a **PhD candidate in IT Convergence & Applied Engineering**.
Before academia I spent years keeping real networks alive — LAN/WAN, VPNs, firewalls, cloud migrations.

---

### ⛓️ My career, as a blockchain

> Every block stores the hash of the one before it. Change my history and the chain breaks. *(The hashes are real SHA-256 — verify them below.)*

```yaml
block: 0                      # genesis
period:    2017 – 2020
data:      BSc IT, First Class Honours · Africa International University
prev_hash: 0000000000000000
hash:      d2a15c98598a405f
```
```yaml
block: 1
period:    2018 – 2022
data:      Networking Consultant, Charleon Solutions · IT Officer, Nation Media Group
prev_hash: d2a15c98598a405f
hash:      ff1f07bc6e024774
```
```yaml
block: 2
period:    2022 – 2025
data:      MSc IT, Distinction, Strathmore · GTA → Assistant Lecturer, AIU · IT Consultant, Doshi Group
prev_hash: ff1f07bc6e024774
hash:      317ef79110139351
```
```yaml
block: 3                      # head of chain
period:    2026 – now
data:      Visiting Professor, AI & Computer Engineering · Tongmyong University, Busan
prev_hash: 317ef79110139351
hash:      ec15491b987beb64  ✅ chain valid
```
```yaml
# ⏳ mempool — pending transaction
tx:        PhD, IT Convergence & Applied Engineering
status:    in progress · awaiting confirmation 🎓
```

<details>
<summary>🔍 Verify the chain yourself</summary>

```python
import hashlib

blocks = [
    ("0", "2017-2020", "BSc IT, First Class Honours | Africa International University"),
    ("1", "2018-2022", "Networking Consultant, Charleon Solutions | IT Officer, Nation Media Group"),
    ("2", "2022-2025", "MSc IT, Distinction, Strathmore | GTA then Assistant Lecturer, AIU | IT Consultant, Doshi Group"),
    ("3", "2026-now",  "Visiting Professor, AI & Computer Engineering | Tongmyong University, Busan"),
]

prev = "0" * 64
for idx, period, data in blocks:
    h = hashlib.sha256(f"{idx}|{period}|{data}|{prev}".encode()).hexdigest()
    print(f"block {idx}: prev={prev[:16]}  hash={h[:16]}")
    prev = h
```

</details>

---

### 🔬 What I work on

| Area | Focus |
|---|---|
| 🌐 **Networks & Infrastructure** | Routing & switching, Python network automation, Linux hardening, virtualization & homelab security testbeds |
| 🔐 **Cryptography & Security** | Foundational & post-quantum signatures, enterprise encryption, network security, IT governance & compliance (ISO, ODPC)|
| ⛓️ **Blockchain & Web3** | Decentralised systems, smart contracts, content provenance, blockchain in AI-driven environments |
| 🤖 **Artificial Intelligence** | AI agents, agent security, workflow automation, computer vision & applied AI |
| 💻 **Software & Open Source** |Python & TypeScript applications, APIs, open tooling, public teaching & research repositories |
| 🖥️ **Infrastructure & Homelab** | Virtualization, self-hosted services, containerization, isolated network & security testbeds |
| 🎓 **Education & Mentorship** | Curriculum design, mentorship systems, SDG 4 |

---

### 🧪 Research & projects

| Project | Stack | Role |
|---|---|---|
| [Blockchain & ML Framework for Detecting Cloned and Refilled Alcohol](https://github.com/rodgersprofessor/Blockchain-and-ML-Framework-for-Detecting-Cloned-and-Refilled-Alcohol) | HTML · MIT | Main |
| [Beyond Efficiency: Community-Aware AI Data Center Siting](https://github.com/torjoymorshad/beyond-efficiency-siting) | Python | Contributor |
| [Your Erasmus Guide](https://github.com/rodgersprofessor/your-erasmus-guide) | TypeScript | Main |
| 🔒 `blockchainlive` / `blockdemo` | Python | Main |

<sub>🔒 = private for now · teaching repos open up as courses go public</sub>

---

### 👨‍🏫 Supervised Student Projects

<details>
<summary><strong>⛓️ Blockchain (6 projects)</strong></summary>

| Project | Repository |
|---|---|
| Internship Certificate Blockchain | [tenzin-blip-ai/internship-certificate-blockchain](https://github.com/tenzin-blip-ai/internship-certificate-blockchain) |
| VeriCert (MKR) | [mynameismkr/VeriCert](https://github.com/mynameismkr/VeriCert) |
| VeriCert (Rajiv) | [rajivtmg-source/vericert](https://github.com/rajivtmg-source/vericert) |
| CertiChain DApp | [Suraj-1010/certichain-dapp](https://github.com/Suraj-1010/certichain-dapp) |
| Arbin Blockchain Project | [chaudharyarbin17-creator/arbin-](https://github.com/chaudharyarbin17-creator/arbin-) |
| Margad2002 *(link to specific repo)* | [margad2002](https://github.com/margad2002) |

</details>

<details>
<summary><strong>🎓 Capstone Projects (5 projects)</strong></summary>

| Team / Project | Description | Repository |
|---|---|---|
| **Team INNOVEXA** | AI/ML campus facility maintenance system | [taimurahman740-art/Team-INNOVEXA](https://github.com/taimurahman740-art/Team-INNOVEXA) |
| **Team Phuyol** | Smart Recycle Bin | [sujan-cpu/Smart-Recycle-Binp](https://github.com/sujan-cpu/Smart-Recycle-Binp) |
| **Korea Unlocked** | Capstone group project | [koreaunlocked282-blip/Group-Work](https://github.com/koreaunlocked282-blip/Group-Work) |
| **Project Navigation** | Navigation system | [7oveisu123-rgb/project-navigation](https://github.com/7oveisu123-rgb/project-navigation) |
| **Smart Attendance** | Automated attendance system | [lamahoney/Smart-Attendance](https://github.com/lamahoney/Smart-Attendance) |

</details>

<details>
<summary><strong>📱 Mobile Programming (7 projects)</strong></summary>

| Project | Repository |
|---|---|
| ShelfLife | [shakil261109/Shelflife](https://github.com/shakil261109/Shelflife) |
| MindMesh | [jitendrahamal58-create/MindMesh](https://github.com/jitendrahamal58-create/MindMesh) |
| Fresh Farm | [karkidipak/Fresh-Farm](https://github.com/karkidipak/Fresh-Farm) |
| UniSphere | [Suraj-1010/UniSphere](https://github.com/Suraj-1010/UniSphere) |
| Xray Client | [xannaxks/xray-client-course-work](https://github.com/xannaxks/xray-client-course-work) |
| Mobile Programming App | [alal23120126-cell/Mobile-programming-Application](https://github.com/alal23120126-cell/Mobile-programming-Application) |
| StudentHub | [ausru035/StudentHub](https://github.com/ausru035/StudentHub) |

</details>

<details>
<summary><strong>🤖 AI & Computer Vision (4 projects)</strong></summary>

| Project | Stack | Repository |
|---|---|---|
| Portable AI Driver Drowsiness & Distraction Detection | Python · OpenCV | [karkidipak/...](https://github.com/karkidipak/Portable-AI-Based-Driver-Drowsiness-and-Distraction-Detection-System) |
| AI-Based Mouse and Keyboard | Python · OpenCV | [alal23120126-cell/Twenty3](https://github.com/alal23120126-cell/Twenty3) |
| Real-Time Weapon Detection System | Python · YOLO | [torjoymorshad/weapon-detection-yolo](https://github.com/torjoymorshad/weapon-detection-yolo) |
| Speed Camera Detection System | Python · OpenCV | [visionX77/Speed-Camera-detection](https://github.com/visionX77/Speed-Camera-detection) |

</details>
---

### 🧭 Currently exploring

Repos I've forked to study and experiment with:

- **Decentralised storage:** [kubo](https://github.com/rodgersprofessor/kubo), [helia](https://github.com/rodgersprofessor/helia) (IPFS)
- **Content provenance:** [c2pa-rs](https://github.com/rodgersprofessor/c2pa-rs), [watermarks-remover](https://github.com/rodgersprofessor/watermarks-remover)
- **Post-quantum crypto:** [mldsa-esp32](https://github.com/rodgersprofessor/mldsa-esp32) (ML-DSA / FIPS 204 on ESP32)
- **Web3:** [wagmi](https://github.com/rodgersprofessor/wagmi), [Block-Certify](https://github.com/rodgersprofessor/Block-Certify)
- **AI agents & simulation:** [agent-office](https://github.com/rodgersprofessor/agent-office), [mesa](https://github.com/rodgersprofessor/mesa), [n8n](https://github.com/rodgersprofessor/n8n)
- **Quantum:** [qiskitdocumentation](https://github.com/rodgersprofessor/qiskitdocumentation)

---

### 🛠️ Toolbox

<p>
  <img src="https://img.shields.io/badge/Cisco-1BA0D7?style=flat-square&logo=cisco&logoColor=white" />
  <img src="https://img.shields.io/badge/Huawei-FF0000?style=flat-square&logo=huawei&logoColor=white" />
  <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white" />
  <img src="https://img.shields.io/badge/Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white" />
  <img src="https://img.shields.io/badge/Microsoft_365-D83B01?style=flat-square&logo=microsoft&logoColor=white" />
  <img src="https://img.shields.io/badge/Solidity-363636?style=flat-square&logo=solidity&logoColor=white" />
</p>

**Certifications:** CCNA · Huawei HCIA Cloud Computing · Cybersecurity & Forensics (Brno University) · Microsoft 365 Security Administration · Design-Led Strategy (University of Sydney)

---

### 🎓 For my students

If you're in one of my classes — Network Architectures, Cryptography, Blockchain, Mobile Programming, or Capstone — lab materials and featured student builds live above. Open an issue if something breaks; that counts as participation. 😉

---

<div align="center">

<img src="https://github-readme-stats.vercel.app/api?username=rodgersprofessor&show_icons=true&hide_border=true&theme=github_dark" height="150" />

<sub>🇰🇪 Nairobi → 🇰🇷 Busan · Speaks English, Kiswahili, Dholuo</sub>

</div>
