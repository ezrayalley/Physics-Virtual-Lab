<div align="center">

# ⚛️ Physics Virtual Lab 🎓

### Experiment. Plot. Understand. Ask the AI.

An AI-enhanced virtual physics laboratory built in **Unity**, with realistic experiments, live graph plotting, animated explanations and an **AI Tutor** that gives feedback on your results.

[![Live Demo](https://img.shields.io/badge/▶_Live_Demo-Play_in_browser-brightgreen?style=for-the-badge)](https://ezrayalley.github.io/Physics-Virtual-Lab/)

![Unity](https://img.shields.io/badge/Unity-Engine-black?logo=unity)
![C#](https://img.shields.io/badge/C%23-Scripting-512BD4?logo=csharp&logoColor=white)
![WebGL](https://img.shields.io/badge/WebGL-Browser-990000?logo=webgl&logoColor=white)
![Gemini](https://img.shields.io/badge/Google-Gemini%20API-4285F4?logo=google&logoColor=white)
![Manim](https://img.shields.io/badge/Manim-Animations-orange)
![Level](https://img.shields.io/badge/Level-High%20School%20Science-orange)

<img width="800" alt="Physics Virtual Lab preview" src="https://github.com/user-attachments/assets/3f41333a-4818-47e8-a1f0-c11882b57454" />

</div>

---

## 🌟 Overview

Physics is full of ideas that are hard to see: motion, oscillations, forces and the errors hidden in real measurements. **Physics Virtual Lab** turns them into an interactive experience.

Students, educators and physics enthusiasts can run virtual experiments, collect data, plot graphs, calculate physical quantities and get intelligent feedback, all from a web browser, with no lab equipment needed.

> 🚀 **Explore laboratory experiments, analyse data and visualise physics like never before.**

---

## ✨ Features

| | Feature | What you can do |
|---|---|---|
| 🧪 | **Interactive virtual experiments** | Set parameters, run the experiment and take measurements, such as timing a simple pendulum. |
| 📈 | **Graph plotting and analysis** | Plot your results and use the graph to calculate physical quantities like *g*. |
| 🎞️ | **Animated physics visualisations** | Watch concepts come alive with **Manim** animations. |
| 💬 | **AI Tutor** | Ask questions about simple harmonic motion and get short, step-by-step explanations. |
| 🤖 | **AI feedback on your experiment** | Compare your result with the accepted value (for example *g* = 9.81 m/s²) and learn why it differs and how to improve. |
| 🛟 | **Built-in fallback feedback** | If the AI cannot be reached, the app still gives local feedback based on your result. |

---


### 📸 Screenshots

| Main menu | Experiment Simulation|
|:---:|:---:|
| <img width="1905" height="833" alt="PVLabimg2" src="https://github.com/user-attachments/assets/3ba2a0dc-a238-43e2-9d76-e73e9ac7c35c" />| <img width="1594" height="862" alt="PVLabimg3" src="https://github.com/user-attachments/assets/d0c69225-90d3-4c02-8b5e-fa5b7eb08f7f" />|

| Experimental Results | Graph Analysis with AI Feedback |
|:---:|:---:|
| <img width="1596" height="880" alt="PVLabimg4" src="https://github.com/user-attachments/assets/a13156eb-544a-44fc-8b98-fbd593534cc7" />| <img width="1598" height="881" alt="Screenshot 2026-12-07 112247" src="https://github.com/user-attachments/assets/3ca61827-5196-4089-bec4-01deeeb03411" />|

---
## 🌐 Live Demo

You can access the app directly by clicking on the link:
https://ezrayalley.github.io/Educational-Simulation-App/

---

## 🎮 How to Use

### 🌐 Web version
1. Open the **[live demo](https://ezrayalley.github.io/Physics-Virtual-Lab/)** in a modern browser.
2. Select an experiment.
3. Perform measurements and generate your results.
4. Plot graphs and calculate the physical quantities.
5. Click the **AI Tutor** button to get feedback on your experiment.

---

## 🧠 How the AI Tutor Works

```mermaid
flowchart LR
    A[🧪 Student runs<br/>an experiment] --> B[📊 Result, e.g. g from<br/>the pendulum]
    B --> C[🤖 Prompt built in Unity<br/>C# scripts]
    C -->|JSON over HTTPS| D[(Google Gemini API)]
    D --> E[💬 Feedback typed<br/>onto the screen]
    E --> A
```

- **Ask AI Tutor:** the student types a physics question, and the tutor answers in simple language. Off-topic questions are politely redirected.
- **AI Feedback:** the tutor gets the student's measured value, compares it with the accepted value and explains possible causes of error, such as the angle of displacement, the length and the number of oscillations. It then suggests how to improve the experiment.

---

## 📚 Educational Objectives

This virtual laboratory helps learners to:

- 🔬 Understand the practical principles of physics.
- 📈 Develop graph plotting and analysis skills.
- ⚠️ Interpret experimental errors and uncertainties.
- 👀 Experience physics through interactive visualisation.
- 💡 Get timely, personalised feedback on their own results.

---

## 🛠️ Technologies Used

| Technology | Used for |
|---|---|
| 🎮 **Unity Engine** | Simulations and user interface |
| 💻 **C#** | Experiment logic and AI integration |
| 🌐 **WebGL** | Running in the browser |
| 📊 **Manim** | Animated explanations |
| 🤖 **Google Gemini API** | AI Tutor and experiment feedback |

---

## 🚀 Run the Project Locally

### Prerequisites
- [Unity Hub](https://unity.com/download) and the Unity version in `ProjectSettings/ProjectVersion.txt`
- A free Gemini API key from [Google AI Studio](https://aistudio.google.com/apikey) (only for the AI features)

### Steps
```bash
git clone https://github.com/ezrayalley/Physics-Virtual-Lab.git
```
1. Open the folder in **Unity Hub**.
2. Select the objects that have the **AITutor** and **AIFeedback** scripts and paste your key into the **Api Key** field in the Inspector.
3. Press **Play**.

To build for the web: **File → Build Settings → WebGL → Build**.

---

## 🤝 Contributing

Contributions are welcome from anyone passionate about:

- 🧠 AI in education
- 🏫 Educational technology
- 🧪 Simulations
- ⚛️ Physics education

---

## 📜 License

This project is licensed under the **MIT License**. See the [LICENSE](LICENSE) file for details.

---

## 📬 Contact

For feedback, collaboration or inquiries:

📧 **Email:** ezra.yalley@gmail.com

---

<div align="center">

🌟 *Transforming physics education through interactive, AI-powered simulations.* 🌟

⭐ If you find this project useful, please give it a star!

</div>
