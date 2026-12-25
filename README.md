# AI-Powered LinkedIn Post Generator

An AI-powered application that generates professional LinkedIn posts using **LangChain, Google's Gemini, and conditional AI agent routing**.

The application analyzes a user's topic, classifies it as either Technology or General, and automatically routes it to the appropriate specialized writer agent.

<p align="center">
  <a href="https://apurba213.github.io/AI-Powered-LinkedIn-Post-Generator/">
    <img src="https://img.youtube.com/vi/_u2Xi5Ypjf4/maxresdefault.jpg"
         alt="AI-Powered LinkedIn Post Generator Demo"
         width="100%">
  </a>
</p>

<p align="center">
  <strong>▶ WATCH THE PROJECT DEMONSTRATION</strong>
  <br>
  <a href="https://apurba213.github.io/AI-Powered-LinkedIn-Post-Generator/">
    Open Full Video Player
  </a>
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

