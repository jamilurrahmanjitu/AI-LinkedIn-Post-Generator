# AI-Powered LinkedIn Post Generator

## Project Overview

An AI-powered LinkedIn Post Generator built using Python, LangChain, and Google Gemini.

The application generates professional LinkedIn posts based on user-provided topics and preferred languages.

## Features

- User-defined topic input
- Multiple language support
- AI-powered topic classification
- Conditional routing
- Tech Writer Agent
- General Writer Agent
- Professional LinkedIn content generation

## Technologies Used

- Python
- LangChain
- Google Gemini API
- Pydantic
- Google Colab

## Agent Architecture

The project consists of three AI agents:

1. **Router Agent:** Classifies topics as Tech or General.
2. **Tech Writer Agent:** Generates technology-related LinkedIn posts.
3. **General Writer Agent:** Generates posts about non-technical topics.

## Routing Logic

The Router Agent analyzes the user's topic.

- If the category is Tech, the request is forwarded to the Tech Writer Agent.
- Otherwise, the request is forwarded to the General Writer Agent.

The selected writer generates the final post in the requested language.

## Example Demonstrations

### Demo 1
- Topic: Artificial Intelligence in Healthcare
- Language: English
- Selected Agent: Tech Writer Agent

### Demo 2
- Topic: Work-Life Balance
- Language: Bengali
- Selected Agent: General Writer Agent

## Installation

Install dependencies:

```bash
pip install langchain langchain-google-genai pydantic
```

Configure your Google Gemini API key using an environment variable named `GOOGLE_API_KEY`.

Run the notebook in Google Colab.

## Output Requirements

- 2–4 short paragraphs
- Professional and engaging tone
- Thoughtful question or call-to-action
- User-selected language

## Author

[Jamilur Rahman]
