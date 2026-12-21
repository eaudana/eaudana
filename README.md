<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://capsule-render.vercel.app/api?type=waving&height=200&color=0:0f766e,100:1e3a8a&text=Udana%20Indumini&fontColor=ffffff&fontSize=52&fontAlignY=38&desc=Software%20Engineering%20%C2%B7%20Audio-Visual%20Forensics&descSize=17&descAlignY=60" />
  <img width="100%" alt="Udana Indumini - Software Engineering, Audio-Visual Forensics" src="https://capsule-render.vercel.app/api?type=waving&height=200&color=0:5eead4,100:93c5fd&text=Udana%20Indumini&fontColor=0f172a&fontSize=52&fontAlignY=38&desc=Software%20Engineering%20%C2%B7%20Audio-Visual%20Forensics&descSize=17&descAlignY=60" />
</picture>

<a href="#current-focus"><img alt="Final-year software engineering student. Teaching machines to spot deepfakes. Building for web and mobile." src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&pause=1200&color=14B8A6&center=true&vCenter=true&width=620&lines=Final-year+software+engineering+student;Teaching+machines+to+spot+deepfakes;Building+for+web+and+mobile" /></a>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logoColor=white)](https://www.linkedin.com/in/udana-indumini-2a9b07255)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:eaudana@gmail.com)
[![HackerRank](https://img.shields.io/badge/HackerRank-00A35C?style=for-the-badge&logo=hackerrank&logoColor=white)](https://www.hackerrank.com/udana_20221179)
[![X](https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/eaudana26)
[![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/ea_udana)

**[About](#about)** · **[Current focus](#current-focus)** · **[Projects](#projects)** · **[Toolbox](#toolbox)** · **[GitHub activity](#github-activity)** · **[Say hello](#say-hello)**

</div>

---

## About

Hi, I'm Udana 👋 I'm a final-year Software Engineering undergraduate at the Institute of Information Technology (IIT), Sri Lanka, studying for a University of Westminster degree.

- 🔬 Researching **multimodal deepfake detection** for my final year project
- 🌱 Learning **React** and **React Native**
- 📍 Based in Panadura, Sri Lanka (UTC+05:30)
- 💬 Ask me about deepfakes, explainable AI, or Android development

## Current focus

**Can the way someone speaks reveal that a video is fake?**

My final year project looks at whether what you *hear* matches what you *see*. It combines audio and visual evidence rather than relying on either one alone.

```mermaid
flowchart LR
    V([Video]) --> A[Audio stream]
    V --> F[Face and lip frames]
    A --> AF[Speech features]
    F --> VF[Visual features]
    AF --> X{Do they agree?}
    VF --> X
    X -->|Consistent| R([Likely real])
    X -->|Mismatch| D([Likely fake])
```

<details>
<summary><b>🧠 Why combine audio and video?</b></summary>
<br>

A fake can look convincing frame by frame and sound convincing on its own. Getting the two to line up as naturally as real speech is a separate problem, and that relationship gives a detector something extra to check.

</details>

<details>
<summary><b>🧪 What am I working with?</b></summary>
<br>

| Area | Tools and data |
| :-- | :-- |
| Visual features | DINOv2, MediaPipe |
| Audio processing | librosa, FFmpeg |
| Datasets | FakeAVCeleb, FaceForensics++ |

</details>

<details>
<summary><b>⚠️ What makes it hard?</b></summary>
<br>

- **Compression:** re-encoded video can lose the fine detail detectors depend on.
- **Generalization:** a detector can do well on one dataset and struggle on another.
- **Legitimate dubbing:** dubbed audio doesn't match the lips, but that doesn't make the video a deepfake.

</details>

## Projects

<details open>
<summary><b>🎭 Multimodal deepfake detection</b> · in progress</summary>
<br>

Final year research project on audio-visual forensics.

`Python` `DINOv2` `MediaPipe` `librosa`

</details>

<details>
<summary><b>🕵️ DeepAgent</b> · scam video detection</summary>
<br>

Analyzes what is said and who is speaking, then fuses the signals with a Random Forest to flag scam videos.

`Python` `BERT` `Whisper` `Resemblyzer` `Random Forest`

</details>

<details>
<summary><b>🔍 Explainable AI for deepfakes</b> · research exploration</summary>
<br>

Explored how to show *why* a model calls something fake, across both audio and video.

`SHAP` `LIME` `Grad-CAM++`

</details>

➡️ **[Browse all my repositories](https://github.com/eaudana?tab=repositories)**

## Toolbox

**Languages**

![Python, Java, Kotlin, C#, JavaScript, TypeScript, HTML and CSS](https://skillicons.dev/icons?i=py,java,kotlin,cs,js,ts,html,css)

**Frameworks, cloud and tools**

![React, .NET, Android Studio, Firebase, Google Cloud, Git and Postman](https://skillicons.dev/icons?i=react,dotnet,androidstudio,firebase,gcp,git,postman)

**Also:** Microsoft SQL Server

## GitHub activity

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com?user=eaudana&theme=transparent&hide_border=true&ring=14B8A6&fire=14B8A6&currStreakLabel=14B8A6&sideLabels=E2E8F0&sideNums=E2E8F0&currStreakNum=E2E8F0&dates=94A3B8" />
  <img alt="GitHub contribution streak for eaudana" src="https://streak-stats.demolab.com?user=eaudana&theme=transparent&hide_border=true&ring=0F766E&fire=0F766E&currStreakLabel=0F766E&sideLabels=1E293B&sideNums=1E293B&currStreakNum=1E293B&dates=64748B" />
</picture>

<details>
<summary><b>📊 Most used languages</b></summary>
<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=eaudana&layout=compact&langs_count=8&hide_border=true&bg_color=00000000&title_color=14B8A6&text_color=E2E8F0" />
  <img alt="Most used languages for eaudana" src="https://github-readme-stats.vercel.app/api/top-langs/?username=eaudana&layout=compact&langs_count=8&hide_border=true&bg_color=00000000&title_color=0F766E&text_color=1E293B" />
</picture>

</details>

</div>

## Say hello

Pick one and it opens an email with the subject filled in:

| I want to... | Click |
| :-- | :-- |
| 💡 Share a paper or idea | [Send an email](mailto:eaudana@gmail.com?subject=Paper%20or%20idea) |
| 🤝 Collaborate | [Send an email](mailto:eaudana@gmail.com?subject=Collaboration%20idea) |
| 💼 Talk about a role | [Send an email](mailto:eaudana@gmail.com?subject=Opportunity) |

<div align="center">
<br>

**Thanks for stopping by!** · [Back to top ↑](#about)

</div>
