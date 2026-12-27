<div align="center">
 
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:3776AB,100:FFD43B&height=200&section=header&text=Personal%20Data%20Collector%20Application&fontSize=32&fontColor=ffffff&animation=fadeIn" alt="Personal Data Collector Application banner" width="100%" />
 
# 📋 Personal Data Collector Application
 
<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&pause=1000&center=true&vCenter=true&width=500&lines=Collect+user+input+with+Python;Explore+data+types+and+memory+IDs;Built+for+beginners" alt="Animated summary" />
 
<br />
 
<img src="https://skillicons.dev/icons?i=python,vscode,git,github" alt="Python, VS Code, Git and GitHub icons" />
 
<br /><br />
 
![Python](https://img.shields.io/badge/Python-3.6%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Interface](https://img.shields.io/badge/Interface-CLI-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)
![Dependencies](https://img.shields.io/badge/Dependencies-None-FF6F00?style=for-the-badge)
 
**[✨ Features](#-features) · [🚀 Quick Start](#-quick-start) · [🔄 Workflow](#-workflow) · [🛣️ Roadmap](#%EF%B8%8F-roadmap)**
 
</div>
 
---
 
## 📖 About
 
A command-line Python application that collects personal details and displays them, most with their **data type** and **memory ID**.
 
## ✨ Features
 
| | Feature | Description |
|---|---|---|
| ⌨️ | Interactive input | Nine guided prompts |
| 🔁 | Type casting | Uses `int()` and `float()` |
| 📱 | Mobile check | Warns if the number is not 10 digits |
| 🔍 | Inspection | Shows `type()` and `id()` |
| 📦 | Lightweight | No external Python libraries |
 
## 🗂️ Data Collected
 
| Icon | Field | Type |
|:---:|---|---|
| 👤 | Full name | `str` |
| 🎂 | Age | `int` |
| 🚻 | Gender | `str` |
| 🎨 | Favorite color | `str` |
| 📏 | Height (cm) | `float` |
| ⚖️ | Weight (kg) | `int` |
| 🏠 | Address | `str` |
| 📞 | Mobile number | `str` |
| 📧 | Email | `str` |
 
## 🚀 Quick Start
 
Save the script as `main.py`, then run:
 
```bash
python main.py
```
 
## 🔄 Workflow
 
```mermaid
flowchart LR
    A([Start]) --> B[Enter details] --> C{10-digit mobile?}
    C -- Yes --> D[Valid message]
    C -- No --> E[Warning message]
    D --> F[Enter email]
    E --> F
    F --> G[Display summary] --> H([End])
```
 
## ⚠️ Limitations
 
<details>
<summary><b>Click to expand</b></summary>
 
- Non-numeric age, height or weight, or a decimal weight, stops the program with a `ValueError`.
- An invalid mobile number is still accepted after the warning.
- Email addresses are not validated.
- Data is not saved after the program exits.
 
</details>
 
## 🛣️ Roadmap
 
- [ ] Re-prompt on invalid input
- [ ] Add email validation
- [ ] Save records to CSV or JSON
- [ ] Organize code into functions
 
## 🔒 Privacy

This is a learning project. Use sample data when testing or sharing output.

---
## 🎥 Video Demonstration

[![Watch Video](https://img.shields.io/badge/🎥-Watch_Video-red?style=for-the-badge)](Video)


<div align="center">
 
**⭐ Star this repository if you find it helpful!**
 
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:FFD43B,100:3776AB&height=100&section=footer" alt="Footer wave" width="100%" />
 
</div>
 
