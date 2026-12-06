<!-- readme-standard: 1.1 -->
# Essay Agent with Tools (AI Bootcamp Assignment 3)

## Overview

A Jupyter notebook for an AI agent that writes an essay about Palestine, suggests images for it and organises both into one answer with a title, the essay, the image ideas and a short summary. It uses LangChain with a local model through Ollama, and defines two tools: a Tavily web search and an image-suggestion tool. The tools are not connected to the agent, so the essay comes from the model alone (see Limitations).

## Project Journey

I built this in May 2026 as the third assignment of an AI engineering bootcamp. The task was an agent system that uses tools to write an essay about Palestine, suggest images for it and organise the result for the reader. It is the last of three bootcamp assignments, after [ai-bootcamp-01-document-analyzer](https://github.com/nhussein2026/ai-bootcamp-01-document-analyzer) and [ai-bootcamp-02-device-advisor-agent](https://github.com/nhussein2026/ai-bootcamp-02-device-advisor-agent).

- **Role:** Sole developer
- **Team:** Solo
- **Dates:** May 2026

## Project Status

**Archived.** Not finished: the agent runs without its tools. The notebook keeps one essay from an earlier run. Kept for reference.

## Technologies

| Category | Used |
| --- | --- |
| Languages | Python |
| Frameworks and Libraries | LangChain (`create_agent`, `@tool`), langchain-ollama, tavily-python, python-dotenv |
| AI model | A local model through Ollama (Gemma 2 2B and Llama 3 were tried) |
| Development Tools | Jupyter Notebook, pip |

## How to Run

Prerequisites: Python 3, pip, Jupyter, [Ollama](https://ollama.com/) with a model pulled, and a Tavily API key.

```bash
git clone https://github.com/nhussein2026/ai-bootcamp-03-essay-agent.git
cd ai-bootcamp-03-essay-agent
pip install -r requirements.txt
cp .example.env .env
```

Put your key in `.env` as `TAVILY_API_KEY=...`. In `main.ipynb`, set the model name in `ChatOllama(model="...")`, then run the cells in order. The model must support tool calling if you connect the tools; `gemma2:2b` does not.

## Project Structure

```text
main.ipynb             the agent: model, system prompt, two tools, essay and output layout
requirements.txt       Python dependencies
.example.env           template for .env (TAVILY_API_KEY)
jupyter_shortcuts.md   Jupyter keyboard shortcuts I kept for myself
```

## Learning

### Key Concepts

- **Local model**: `ChatOllama` runs the model on my own machine through Ollama.
- **Tools**: two functions marked with LangChain's `@tool`: one returns Tavily web search results, one returns image ideas.
- **Output format in the prompt**: the system prompt asks for a title, the essay, 3–6 image ideas and a 3–5 line summary.

## Limitations

**Known bugs**
- `tools=[suggest_image]` is commented out and the Tavily tool is never passed to the agent, so the agent uses no tools.
- `ChatOllama()` has no model set; the model names are commented out.
- `organize_content` is called with an empty image list, so the image section of the final output is empty.

**Missing features**
- The image tool returns the same three ideas every time; it does not read the essay.
- It is one agent, not the multi-agent system the task asked for.

**Technical limitations**
- The versions in `requirements.txt` are not pinned.

## Credits

- The assignment and the essay topic were set by the AI engineering bootcamp.

## License

No licence: all rights reserved. © 2026 Nasser Hussein.
