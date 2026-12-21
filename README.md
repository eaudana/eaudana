<div align="center">

<img width="100%" alt="Udana Indumini - Software Engineer, React Native and mobile" src="./banner.svg" />

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logoColor=white)](https://www.linkedin.com/in/udana-indumini-2a9b07255)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:eaudana@gmail.com)
[![HackerRank](https://img.shields.io/badge/HackerRank-00A35C?style=for-the-badge&logo=hackerrank&logoColor=white)](https://www.hackerrank.com/udana_20221179)
[![X](https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/eaudana26)
[![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/ea_udana)

**[About](#about)** · **[Project](#project)** · **[Toolbox](#toolbox)** · **[GitHub activity](#github-activity)** · **[Say hello](#say-hello)**

</div>

---

## About

Hi, I'm Udana 👋 I'm a Software Engineer at **Innovative-e Pvt Ltd**, Sri Lanka, and mobile app development with **React Native** is what I love most.

- 💼 Software Engineer at Innovative-e Pvt Ltd
- 📱 Happiest building mobile apps with **React Native**
- 🎓 Final-year Software Engineering undergraduate at the Institute of Information Technology (IIT), Sri Lanka, for a University of Westminster degree
- 🔬 Currently building an **audio-visual deepfake detector** for my final year project
- 📍 Based in Nugegoda, Sri Lanka (UTC+05:30)
- 💬 Ask me about React Native, React, or deepfake detection

## Project

### 🎭 Plosive-anchored deepfake detection

`Final year project` `In progress`

**Say "P", "B" or "M" and your lips have to close. Does the video show it?**

Instead of scanning every frame, this system listens for those three sounds and checks the lips only at those moments. The idea being tested: in real speech, the lips start shaping the next sound while they're still closed. Generated speech often can't look far enough ahead to copy that.

```mermaid
flowchart TD
    V([Video]) --> A[Audio track]
    V --> F[Video frames]
    A --> P[Find P, B and M sounds]
    P -->|only at these moments| L[Lip features from DINOv2]
    F --> L
    P --> C[Cross-attention fusion]
    L --> C
    C --> S[Compare with real speech]
    S --> R([Anomaly score])
```

<details>
<summary><b>🧠 How does it decide?</b></summary>
<br>

It trains on **real videos only**. It learns what natural lip and sound timing looks like, then scores how far a new clip strays from it. The aim is to avoid depending on examples of any one type of fake.

</details>

<details>
<summary><b>🧪 What is it built with?</b></summary>
<br>

| Stage | Tools |
| :-- | :-- |
| Split audio and video | FFmpeg |
| Track the lips | MediaPipe |
| Detect P, B and M | librosa or forced alignment |
| Extract visual features | DINOv2 with registers, frozen |
| Fuse audio and visuals | Cross-attention |
| Score anomalies | Mahalanobis distance or an autoencoder |
| Datasets | FakeAVCeleb, FaceForensics++ |

</details>

<details>
<summary><b>⚠️ What makes it hard?</b></summary>
<br>

- **Face swaps:** they can keep the original lip movement, so this cue may be weaker there.
- **Compression:** re-encoded video can lose fine lip detail.
- **Legitimate dubbing:** a dubbed advert doesn't match the lips either, but it isn't a deepfake.

</details>

## Toolbox

**Mobile and web**

![React Native](https://img.shields.io/badge/React_Native-087EA4?style=for-the-badge&logo=react&logoColor=white)

![React, Next.js, Android Studio, HTML and CSS](https://skillicons.dev/icons?i=react,nextjs,androidstudio,html,css)

**Languages**

![TypeScript, JavaScript, Kotlin, Java, C# and Python](https://skillicons.dev/icons?i=ts,js,kotlin,java,cs,py)

**Backend and data**

![SQL](https://img.shields.io/badge/SQL-336791?style=for-the-badge&logoColor=white) ![SQL Server](https://img.shields.io/badge/SQL_Server-A91D22?style=for-the-badge&logoColor=white)

![.NET, Firebase and Google Cloud](https://skillicons.dev/icons?i=dotnet,firebase,gcp)

**DevOps and tools**

![Azure DevOps](https://img.shields.io/badge/Azure_DevOps-0078D7?style=for-the-badge&logoColor=white)

![Git and Postman](https://skillicons.dev/icons?i=git,postman)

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
