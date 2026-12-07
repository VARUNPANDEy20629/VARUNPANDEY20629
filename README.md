<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=230&section=header&text=Varun%20Pandey&fontSize=62&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=CSE%20Student%20%7C%20Aspiring%20Full%20Stack%20Developer&descAlignY=58&descSize=20" width="100%"/>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=24&pause=1000&color=00F7FF&center=true&vCenter=true&width=700&lines=Hi+there!+%F0%9F%91%8B+I'm+Varun+Pandey;Computer+Science+%26+Engineering+Student;Building+things+with+Java%2C+Python+%26+JavaScript;Solving+problems+on+LeetCode+daily+%F0%9F%A7%A0;Open+to+internships+%26+collaborations+%F0%9F%9A%80" alt="Typing SVG" />

<br/><br/>

<a href="https://www.linkedin.com/in/varun-pandey-0208a4435/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/></a>
<a href="mailto:pandeyvarun2006@gmail.com"><img src="https://img.shields.io/badge/Gmail-Email%20Me-D14836?style=for-the-badge&logo=gmail&logoColor=white"/></a>

</div>

---

## 👨‍💻 About Me

I'm **Varun Pandey**, a Computer Science & Engineering student with a strong interest in technology and software development. I enjoy turning ideas into working projects, from Java applications to AI-powered web tools, and I practise problem solving every day to sharpen my fundamentals.

<div align="center">

| | |
|---|---|
| 🎓 **Studying** | Computer Science & Engineering |
| 💼 **Aiming to be** | Full Stack Developer |
| 💻 **Languages** | C · Python · Java · JavaScript |
| 🔭 **Currently building** | Full-stack & AI-powered applications |
| 🧩 **Practising** | Data Structures & Algorithms on LeetCode |
| 🌱 **Learning** | Web development, AI/ML, open source |
| 📫 **Reach me at** | pandeyvarun2006@gmail.com |

</div>

> 💬 *Learn. Build. Break. Repeat.*

---

## 🛠️ Tech Stack

<div align="center">

<img src="https://skillicons.dev/icons?i=c,cpp,java,py,js,html,css&theme=dark" /><br/><br/>
<img src="https://skillicons.dev/icons?i=react,nodejs,git,github,vscode,linux&theme=dark" /><br/><br/>
<img src="https://skillicons.dev/icons?i=mysql,mongodb,postman,figma&theme=dark" />

</div>

---

## 🚀 Featured Projects

<div align="center">

<table>
<tr>
<td align="center" width="50%">

### 🏋️ FitTrack
**Gym Membership & Access Management System**

Foundation-level application for the Media, Sports & Entertainment domain.

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)

[📂 View Repo](https://github.com/VARUNPANDEy20629/Capstone-CP086-Varun)

</td>
<td align="center" width="50%">

### 🩺 Hybrid TB Diagnostic System
**Hybrid approach for TB screening support**

> ⚠️ Educational project, not a diagnostic device.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)

[📂 View Repo](https://github.com/VARUNPANDEy20629/Hybrid-TB-Diagnostic-System)

</td>
</tr>
<tr>
<td align="center" width="50%">

### 🎤 Interview Mirror
**AI Interview Personality Analyzer**

An AI interviewer that evaluates more than just technical answers.

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)

[📂 View Repo](https://github.com/VARUNPANDEy20629/Interview-Mirror-)

</td>
<td align="center" width="50%">

### 🧠 Problem Solving
**Daily LeetCode solutions**

Consistent practice in data structures & algorithms.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)

[📂 View Repo](https://github.com/VARUNPANDEy20629/Problemsloving)

</td>
</tr>
<tr>
<td align="center" colspan="2">

### 🌐 Portfolio: varunpandey-dev
**Full Stack Developer | Software Developer | CSE Student**

![CSS](https://img.shields.io/badge/CSS-1572B6?style=flat-square&logo=css3&logoColor=white)

[📂 View Repo](https://github.com/VARUNPANDEy20629/varunpandey-dev)

</td>
</tr>
</table>

</div>

---

## 🐍 Contribution Snake
name: Generate Snake

on:
  schedule:
    - cron: "0 0 * * *"   # runs every day
  workflow_dispatch:       # lets you run it manually
  push:
    branches:
      - main

permissions:
  contents: write

jobs:
  generate:
    runs-on: ubuntu-latest
    timeout-minutes: 10
    steps:
      - name: Generate snake SVGs
        uses: Platane/snk/svg-only@v3
        with:
          github_user_name: ${{ github.repository_owner }}
          outputs: |
            dist/github-contribution-grid-snake.svg
            dist/github-contribution-grid-snake-dark.svg?palette=github-dark

      - name: Push to output branch
        uses: crazy-max/ghaction-github-pages@v3.1.0
        with:
          target_branch: output
          build_dir: dist
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
## 📫 Let's Connect

<div align="center">

<a href="https://www.linkedin.com/in/varun-pandey-0208a4435/">
  <img src="https://img.shields.io/badge/LinkedIn-Varun%20Pandey-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/>
</a>
<a href="mailto:pandeyvarun2006@gmail.com">
  <img src="https://img.shields.io/badge/Email-pandeyvarun2006%40gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white"/>
</a>

</div>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2c5364,50:203a43,100:0f2027&height=140&section=footer" width="100%"/>
