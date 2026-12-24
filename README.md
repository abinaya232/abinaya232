<div align="center">


<h2>எல்லா புகழும் இறைவனுக்கே</h2>
<h1 align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=30&pause=1000&color=36BCF7&center=true&vCenter=true&width=600&lines=Hi+%F0%9F%91%8B%2C+I'm+Abinaya" alt="Typing SVG" />
</h1>

### Pre-Final Year CSE Student | Aspiring Software Engineer

Building backend systems, AI-powered applications, and solving problems with code.

<p>
  <a href="https://github.com/abinaya232">
    <img src="https://img.shields.io/github/followers/abinaya232?label=Followers&style=for-the-badge&logo=github" />
  </a>
  <a href="https://github.com/abinaya232?tab=repositories">
    <img src="https://img.shields.io/badge/Repositories-View-blue?style=for-the-badge&logo=github" />
  </a>
</p>

</div>

---


## 👩‍💻 About Me

I am a Pre-Final Year Computer Science and Engineering student passionate about building scalable software solutions and exploring emerging technologies. My primary interests lie in **Backend Development, Software Engineering, and Generative AI**, with hands-on experience in developing RESTful APIs, database-driven applications, and AI-powered systems. I actively strengthen my problem-solving skills through Data Structures and Algorithms while exploring **Large Language Models (LLMs), Retrieval-Augmented Generation (RAG), and Cloud Technologies**. I enjoy turning ideas into practical applications and continuously expanding my technical knowledge through projects and hands-on learning.

---

## 🛠️ My Skills

### Programming Languages

<p>
  <img src="https://skillicons.dev/icons?i=java,python,mysql&perline=6" />
</p>

### Backend & Databases

<p>
  <img src="https://skillicons.dev/icons?i=fastapi,spring,postgres,mysql&perline=6" />
</p>

### AI / Data

<p>
  <img src="https://skillicons.dev/icons?i=python,sklearn&perline=6" />
</p>

### Tools & Cloud

<p>
  <img src="https://skillicons.dev/icons?i=git,github,docker,gcp,vscode,postman&perline=6" />
</p>

## 💼 Experience

### Backend Developer Intern — QiBr
*June 2026 – November 2026*

- **Backend Architecture & API Development:** Developed modular backend services using **Python and FastAPI**, building RESTful APIs for application workflows and frontend integration.
- **Database Design & Management:** Implemented database models and persistence layers using **PostgreSQL and SQLAlchemy**, managing data relationships and schema migrations with **Alembic**.
- **Authentication & Security:** Implemented **JWT-based authentication** covering user registration, login, access-token validation, and refresh-token workflows.
- **LLM Integration:** Integrated **OpenAI GPT-4o-mini** into backend services to support intelligent conversational workflows and context-aware responses.
- **RAG Pipeline Development:** Built document ingestion and retrieval workflows using **ChromaDB**, enabling similarity-based retrieval and context-grounded AI responses.
- **Streaming API Development:** Implemented streaming AI chat responses to deliver generated content incrementally and support responsive frontend interactions.

**Technologies:** Python, FastAPI, PostgreSQL, SQLAlchemy, Alembic, JWT, REST APIs, OpenAI API, ChromaDB, RAG, Git


---


## 📂 Projects

- 🔹 **VDesign AI – AI-Powered Interior Design Platform** (*Python, FastAPI, PostgreSQL, LangChain, ChromaDB*) — [GitHub](YOUR_VDESIGN_REPO_LINK)

  Developed RESTful backend APIs for an AI-powered interior design application. Integrated an LLM-powered RAG pipeline using LangChain and ChromaDB for context-aware information retrieval and response generation. Implemented JWT authentication, conversational session management, and persistent chat history using PostgreSQL and SQLAlchemy.

- 🤖 **Multi-Agent Academic Project Mentor** (*Python, FastAPI, React, LLMs, RAG, PostgreSQL*) — [GitHub](YOUR_MENTOR_REPO_LINK)

  Designed a multi-agent AI system to assist students throughout the academic project lifecycle, from intelligent idea generation to research gap analysis and documentation. Integrated LLMs and RAG for research-based assistance and developed structured project planning workflows based on domain, team size, budget, and project duration.

- 🛣️ **Pothole Hunter – AI-Driven Smart Road Condition Monitoring** (*React Native, React, Node.js, MySQL, GPS*) — [GitHub](YOUR_POTHOLE_REPO_LINK)

  Developed 15+ reusable React Native components for a mobile-based road condition monitoring application. Implemented GPS-based location tracking and clustering for pothole reporting, along with offline data synchronization to maintain report availability during network interruptions. Collaborated with a six-member development team using Git-based version control.



## 💡 Areas of Interest

- Backend Engineering
- Generative AI
- Large Language Models
- Retrieval-Augmented Generation (RAG)
- REST API Development
- Database Systems
- Data Structures & Algorithms
- Cloud Computing

---

## 📚 Currently Learning

- Advanced Data Structures & Algorithms
- Backend System Design
- Generative AI Applications
- RAG Pipelines
- Cloud Deployment
- Scalable Backend Architecture


## 🧩 LeetCode Statistics

<p align="center">
  <a href="https://leetcode.com/u/nBZDo8LjHt/">
    <img src="https://leetcard.jacoblin.cool/nBZDo8LjHt?theme=dark&font=Baloo_2&ext=contest" alt="LeetCode Statistics" />
  </a>
</p>





## 📊 GitHub Statistics

<p align="center">
  <img
    src="https://github-readme-stats.vercel.app/api?username=abinaya232&show_icons=true&theme=radical&rank_icon=percentile"
    alt="GitHub Stats"
  />
</p>



name: Update Space Shooter Game

on:
  schedule:
    - cron: '0 0 * * *'
  workflow_dispatch:

permissions:
  contents: write

jobs:
  update-game:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v6
        with:
          fetch-depth: 2

      - name: Generate Space Shooter
        uses: czl9707/gh-space-shooter@v2
        with:
          github-token: ${{ secrets.GITHUB_TOKEN }}
          username: abinaya232
          output-path: 'game.gif'
          strategy: 'random'


<p align="center">
  <img
    src="https://github-readme-stats.vercel.app/api/top-langs/?username=abinaya232&layout=compact&theme=radical&langs_count=8"
    alt="Most Used Languages"
  />
</p>


## 🚀 GitHub Space Shooter

<p align="center">
  <img src="./game.gif" width="800" alt="GitHub Space Shooter Animation"/>
</p>


