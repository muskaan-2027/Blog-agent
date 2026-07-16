# 📝 Blog Writing Agent

An AI-powered multi-agent blog generation system built using **LangGraph**, **Google Gemini 2.5 Flash**, **Tavily Search API**, and **Streamlit**. The application automatically researches a topic, creates a structured outline, generates blog sections in parallel, inserts AI-generated images, and produces a downloadable Markdown blog.

---

## 🚀 Features

- 🤖 Multi-agent workflow powered by LangGraph
- 🔍 Automatic web research using Tavily Search API
- 🧠 Intelligent routing between Closed-Book, Hybrid, and Open-Book modes
- 📋 Automatic blog outline generation
- ⚡ Parallel blog section generation using Worker agents
- 🖼️ AI image generation with Gemini 2.5 Flash Image
- 📑 Markdown blog generation
- 📦 Download complete blog with generated images
- 📂 View previously generated blogs
- 📊 Interactive Streamlit dashboard with workflow visualization

---

## 🏗️ Architecture

```
                 User Topic
                     │
                     ▼
               Router Agent
                     │
          ┌──────────┴──────────┐
          │                     │
     Closed Book          Research Needed
          │                     │
          ▼                     ▼
                    Tavily Search API
                           │
                           ▼
                  Research Agent
                           │
                           ▼
                  Orchestrator Agent
                           │
             Creates Structured Plan
                           │
                           ▼
                  Parallel Worker Agents
                           │
                           ▼
                     Reducer Agent
                           │
            Merge + Image Planning
                           │
                           ▼
            Gemini Image Generation
                           │
                           ▼
               Final Markdown Blog
```

---

# 📂 Project Structure

```
blog-writing-agent/
│
├── bwa_backend.py          # LangGraph workflow
├── bwa_frontend.py         # Streamlit frontend
├── images/                 # Generated images
├── .env                    # API Keys
├── requirements.txt
├── README.md
└── generated_blog.md
```

---

# ⚙️ Technologies Used

| Technology | Purpose |
|------------|---------|
| Python | Backend Development |
| LangGraph | Multi-Agent Workflow |
| Google Gemini 2.5 Flash | Blog Generation |
| Gemini Image Model | AI Image Generation |
| Tavily Search API | Real-time Web Search |
| Streamlit | Interactive Dashboard |
| Pydantic | Structured Output Validation |
| LangChain | LLM Integration |
| Markdown | Blog Export |

---

# 🧠 Workflow

### 1. Router Agent

- Receives the user's topic.
- Determines whether external research is required.
- Selects one of three execution modes:
  - Closed Book
  - Hybrid
  - Open Book
- Generates optimized search queries if research is needed.

---

### 2. Research Agent

- Uses Tavily Search API.
- Retrieves relevant web articles.
- Extracts titles, URLs, snippets, and publication dates.
- Removes duplicate sources.
- Creates structured evidence for downstream agents.

---

### 3. Orchestrator Agent

- Generates the complete blog outline.
- Splits the article into multiple writing tasks.
- Assigns:
  - Goal
  - Target word count
  - Constraints
  - Tags
  - Citation requirements

---

### 4. Worker Agents

Each worker independently writes one section of the blog.

Responsibilities include:

- Following the outline
- Maintaining writing style
- Adding citations when required
- Including code snippets if requested

Workers execute in parallel using LangGraph's **Send** functionality.

---

### 5. Reducer Agent

The Reducer:

- Collects all worker outputs
- Orders sections correctly
- Merges them into a complete Markdown document
- Plans image placement
- Replaces placeholders with generated images

---

### 6. Image Generation

If diagrams are beneficial,

Gemini Image API generates:

- Architecture diagrams
- Workflow illustrations
- Technical flowcharts

Generated images are automatically stored inside:

```
images/
```

---

# 🖥️ Streamlit Dashboard

The application provides an interactive dashboard where users can:

- Enter a blog topic
- Generate blogs
- View execution progress
- Inspect generated plans
- Review research evidence
- Preview Markdown
- Download blogs
- Download images
- Load previously generated blogs

---

# 📥 Installation

Clone the repository

```bash
git clone https://github.com/muskaan-2027/Blog-agent.git
```

Move inside the project

```bash
cd Blog-agent
```

Install dependencies

```bash
pip install -r requirements.txt
```

---

# 🔑 Environment Variables

Create a `.env` file.

```env
GOOGLE_API_KEY=YOUR_GEMINI_API_KEY
TAVILY_API_KEY=YOUR_TAVILY_API_KEY
```

---

# ▶️ Run the Application

```bash
streamlit run bwa_frontend.py
```

---

# 📤 Outputs

The project generates:

- Markdown blog
- AI-generated images
- Downloadable ZIP bundle
- Workflow execution logs

---

# 📸 Sample Output

The generated blog includes:

- Structured headings
- Technical explanations
- Code snippets
- Citations
- AI-generated illustrations

---

# 📈 Future Improvements

- PDF Export
- Word Document Export
- Multi-language blog generation
- SEO optimization
- Citation formatting (APA/IEEE)
- Blog publishing to Medium/Dev.to
- Persistent vector database
- Human feedback loop

---

# 📚 References

- Google Gemini API
- LangGraph Documentation
- LangChain Documentation
- Streamlit Documentation
- Tavily Search API Documentation
- Pydantic Documentation

---

# 👩‍💻 Author

**Muskaan**

GitHub: https://github.com/muskaan-2027

---

# ⭐ If you found this project useful, consider giving it a star!
