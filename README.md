# 🚀 AI BlogBoard - Multi-Agentic Blog Generation

An AI-powered Multi-Agent Blog Generation platform that automates researching, writing, organizing, and managing high-quality blog articles using Large Language Models (LLMs), external APIs, and intelligent agent workflows.

This project demonstrates how multiple AI agents can collaborate to generate informative, well-structured blog posts with minimal human intervention.

---

# 📸 Project Preview

> *(Add screenshots of your project here)*

---

# ✨ Features

- 🤖 Multi-Agent AI Workflow
- 📝 Automatic Blog Generation
- 🔍 AI-Powered Research using Tavily Search
- 📰 News Integration
- 🖼️ Automatic Image Retrieval using Unsplash API
- ☁️ Cloudflare R2 Storage Support
- ⚡ Powered by Groq Llama 3.3
- 🌐 Interactive Web Interface
- 📂 Modular Project Structure
- 🔐 Environment Variable Configuration

---

# 🛠️ Tech Stack

### Programming Language

- Python 3.13+

### AI & LLM

- LangGraph
- LangChain
- Groq API

### APIs

- Tavily API
- Guardian API
- Unsplash API

### Cloud

- Cloudflare R2

### Backend

- Python
- Pydantic

### Frontend

- HTML
- CSS
- JavaScript

---

# 📁 Project Structure

```
Multi-Agentic-Blog-Generation
│
├── blogboard
│   ├── agents
│   ├── config
│   ├── data
│   ├── graph
│   ├── services
│   ├── tools
│   ├── web
│   └── run.py
│
├── .env.example
├── pyproject.toml
├── README.md
└── LICENSE
```

---

# ⚙️ Installation

## Clone Repository

```bash
git clone https://github.com/Asish0707/AI-BlogBoard.git

cd AI-BlogBoard
```

## Create Virtual Environment

```bash
python -m venv venv
```

### Windows

```bash
venv\Scripts\activate
```

### Linux / macOS

```bash
source venv/bin/activate
```

---

## Install Dependencies

```bash
pip install -e .
```

---

# 🔑 Environment Variables

Create a `.env` file in the root directory and add the following:

```env
# LLM
llm__api_key=YOUR_GROQ_API_KEY

# Cloudflare R2
r2__account_id=YOUR_ACCOUNT_ID
r2__access_key_id=YOUR_ACCESS_KEY
r2__secret_access_key=YOUR_SECRET_KEY
r2__bucket_name=YOUR_BUCKET_NAME

# Content APIs
content__tavily_api_key=YOUR_TAVILY_API_KEY
content__guardian_api_key=YOUR_GUARDIAN_API_KEY
content__unsplash_api_key=YOUR_UNSPLASH_API_KEY

# Monitoring
OPIK_API_KEY=
OPIK_PROJECT_NAME=blogboard

SENTRY_DSN=
```

---

# ▶️ Run the Project

```bash
python blogboard/run.py
```

---

# 📚 APIs Used

- Groq API
- Tavily Search API
- Guardian API
- Unsplash API
- Cloudflare R2

---

# 🎯 Future Improvements

- User Authentication
- Blog Editor
- PDF Export
- Blog Scheduling
- AI Image Generation
- Multi-language Blog Support
- SEO Optimization
- Admin Dashboard

---

# 🤝 Contributing

Contributions are welcome!

1. Fork the repository
2. Create a new branch

```bash
git checkout -b feature-name
```

3. Commit your changes

```bash
git commit -m "Added new feature"
```

4. Push

```bash
git push origin feature-name
```

5. Open a Pull Request

---

# 👨‍💻 Maintained By

## Asish

**Data Science & AI Enthusiast**

GitHub: https://github.com/Asish0707

---

# 🙏 Acknowledgement

This repository is a customized and maintained version of an open-source BlogBoard project. It has been modified for learning, experimentation, and portfolio purposes while respecting the original open-source license.

---

# ⭐ Support

If you found this project useful, please consider giving it a ⭐ on GitHub.

It helps others discover the project and motivates further development.