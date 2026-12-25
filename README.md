# AI-Powered LinkedIn Post Generator

An AI-powered application that generates professional LinkedIn posts using **LangChain, Google's Gemini, and conditional AI agent routing**.

The application analyzes a user's topic, classifies it as either Technology or General, and automatically routes it to the appropriate specialized writer agent.

---

## 🎬 Project Demo Video

Watch the complete demonstration of the AI-Powered LinkedIn Post Generator.

<p align="center">
  <a href="https://apurba213.github.io/AI-Powered-LinkedIn-Post-Generator/">
    <img src="https://img.youtube.com/vi/_u2Xi5Ypjf4/maxresdefault.jpg"
         alt="AI-Powered LinkedIn Post Generator Demo"
         width="100%">
  </a>
</p>

<p align="center">
  <a href="https://apurba213.github.io/AI-Powered-LinkedIn-Post-Generator/">
    <img src="https://img.shields.io/badge/▶_PLAY_PROJECT_DEMO-238636?style=for-the-badge&logo=youtube&logoColor=white"
         alt="Play Project Demo">
  </a>
</p>

<p align="center">
  Click the thumbnail or button to open the interactive video player and watch the complete demonstration.
</p>

---

## Project Overview

The AI-Powered LinkedIn Post Generator is designed to automate professional LinkedIn content creation.

Users provide:

- A topic for their LinkedIn post.
- A preferred language: English, Bengali, or German.

The system analyzes the topic, selects the appropriate writer agent, and generates an engaging LinkedIn post.

## Key Features

- **Multi-language Generation:** Supports English, Bengali, and German.
- **Intelligent Topic Classification:** Classifies topics into Tech or General categories.
- **Conditional Agent Routing:** Uses LangChain's RunnableBranch to select the appropriate writer.
- **Specialized AI Writers:** Separate Tech Writer and General Writer agents.
- **Professional Content:** Generates 2–4 short paragraphs.
- **Engaging Endings:** Includes a thoughtful question or call to action.
- **Relevant Hashtags:** Adds 3–5 hashtags to each generated post.
- **Input Validation:** Checks user input and supported languages.
- **Error Handling:** Handles common API and application errors.

## System Architecture

The system follows a conditional multi-agent architecture.

```text
                 User Input
              (Topic + Language)
                      |
                      v
           Topic Classification Chain
                      |
                      v
           Structured Classification
                (Tech / General)
                      |
                      v
               Conditional Router
                (RunnableBranch)
                  /         \
                 /           \
                v             v
          Tech Writer     General Writer
             Agent            Agent
                \             /
                 \           /
                  v         v
             Generated LinkedIn Post
                      |
                      v
              Professional Output
           (Selected Language + Hashtags)
```

## Specialized AI Agents

### 1. Topic Classification Agent

Analyzes the submitted topic and classifies it as:

- **Tech:** Artificial Intelligence, Machine Learning, Data Science, Software Engineering, Cloud Computing, and related topics.
- **General:** Education, Leadership, Productivity, Communication, Personal Development, Business, and other non-technology topics.

The classification output is validated using a Pydantic schema.

### 2. Tech Writer Agent

Creates professional technology-focused LinkedIn posts with relevant technical insights, explanations, and practical perspectives.

### 3. General Writer Agent

Creates engaging posts about education, leadership, productivity, personal development, business, and other general subjects.

## Conditional Routing Logic

The project uses LangChain's LCEL and `RunnableBranch` to route topics automatically.

```python
writer_router = RunnableBranch(
    (
        lambda x: x["classification"].category == "Tech",
        tech_writer_chain
    ),
    general_writer_chain
)
```

If the classification is `Tech`, the Tech Writer Agent is selected. Otherwise, the General Writer Agent is selected.

## Demonstration Results

Both required demonstration scenarios were successfully tested.

### Demonstration 1: Tech Topic — English

**Input Topic:** The Impact of Artificial Intelligence in Healthcare

**Language:** English

**Classification:** Tech

**Selected Agent:** Tech Writer Agent

<p align="center">
  <img src="images/tech_english_output.png"
       alt="English Tech Demonstration"
       width="100%">
</p>

### Demonstration 2: General Topic — Bengali

**Input Topic:** শিক্ষার্থীদের জীবনে শৃঙ্খলার গুরুত্ব

**Language:** Bengali

**Classification:** General

**Selected Agent:** General Writer Agent

<p align="center">
  <img src="images/general_bengali_output.png"
       alt="Bengali General Demonstration"
       width="100%">
</p>

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Google Gemini | Large Language Model |
| LangChain | LLM application framework |
| LCEL | Chain composition |
| RunnableBranch | Conditional routing |
| Pydantic | Structured output validation |
| Google Colab | Development environment |

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/Apurba213/AI-Powered-LinkedIn-Post-Generator.git

cd AI-Powered-LinkedIn-Post-Generator
```

### 2. Install Dependencies

Install all required Python packages using:

```bash
pip install -r requirements.txt
```

### 3. Configure Gemini API Key

1. Obtain an API key from [Google AI Studio](https://aistudio.google.com/).
2. Open your Google Colab notebook.
3. Add your API key to Colab Secrets using the name `GOOGLE_API_KEY`.
4. Enable notebook access to the secret.

**Important:** Never upload your actual API key or other credentials to GitHub.

### 4. Run the Notebook

Open `LinkedIn_AI_Generator.ipynb` in Google Colab and execute the notebook cells in order.

## Repository Structure

```text
AI-Powered-LinkedIn-Post-Generator/
│
├── LinkedIn_AI_Generator.ipynb
├── requirements.txt
├── README.md
├── index.html
│
└── images/
    ├── tech_english_output.png
    └── general_bengali_output.png
```

## Learning Outcomes

Through this project, I gained practical experience with:

- Building LLM-powered applications using LangChain.
- Working with Google's Gemini model.
- Creating structured outputs with Pydantic.
- Designing specialized AI agents.
- Implementing conditional routing with LCEL.
- Using `RunnableBranch` for dynamic workflow execution.
- Validating user inputs and handling application errors.
- Developing multilingual AI content generation workflows.

## Future Improvements

- Add more specialized writing agents.
- Support additional languages.
- Introduce tone and writing-style customization.
- Build a web-based user interface.
- Add LinkedIn post editing and regeneration features.
- Implement evaluation metrics for generated content quality.

## Conclusion

This project demonstrates how multiple specialized AI components can work together to create an intelligent content generation system.

By combining structured classification, conditional routing, and specialized writer agents, the application provides an organized and flexible approach to automated LinkedIn content creation.

---

## Author

**Apurba Barua**

CSE Student | Aspiring Data Engineer | AI/ML Enthusiast

- **GitHub:** [Apurba213](https://github.com/Apurba213)
- **LinkedIn:** [Apurba Barua](https://www.linkedin.com/in/apurba-barua-a1b79a188/)

---

<p align="center">
  <strong>Built with Python, LangChain, and Google Gemini.</strong>
  <br>
  Exploring practical applications of AI agents and LLM-powered systems.
</p>

<p align="center">
  <a href="https://apurba213.github.io/AI-Powered-LinkedIn-Post-Generator/">
    ▶ Watch the Project Demo
  </a>
</p>
