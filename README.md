# GRIFF --- General-Purpose AI Agent

GRIFF is a custom tool-using AI agent built in Python in Google Colab.
It uses Groq's API with `openai/gpt-oss-20b` as its language-model brain
and ten Python tools.

Its central workflow is **Think → Act → Observe → Think → Respond**. The
model interprets a request and proposes structured tool calls; Python
routes and executes those calls; their results are returned to the model
as observations; the model then answers or requests another tool.

## Features

-   LLM-directed tool selection using Groq function calling.
-   Ten tools: web search, calculator, time, weather, image generation,
    Wikipedia, currency conversion, date/calendar, file reading, and URL
    reading.
-   Multi-tool execution in one request.
-   Conversation history and basic JSON-backed saved facts.
-   Exception handling and a maximum execution-iteration limit.
-   Gradio browser chat interface.

## Architecture

``` text
User → Gradio → griff_chat()
                  |
                  v
             Groq LLM (THINK)
                  |
             Tool requested?
              /        \
            No          Yes
            |            |
        Final text   Tool router
                         |
                    Python tool (ACT)
                         |
                    Tool result
                    (OBSERVE)
                         |
                    Back to LLM
                         |
                  Final response
```

## Tools

  -----------------------------------------------------------------------
  Function                Purpose                 Implementation
  ----------------------- ----------------------- -----------------------
  `web_search`            Web search              `ddgs`

  `calculator`            Safe arithmetic subset  Python AST

  `time_checker`          Time by timezone        `datetime`, `pytz`

  `weather_checker`       Current weather by city Open-Meteo

  `image_generator`       Generate images         Hugging Face Inference

  `wikipedia_search`      Wikipedia search        Wikipedia API

  `currency_converter`    Currency conversion     Frankfurter API

  `date_calendar`         Date and weekday        `datetime`
                          information             

  `file_reader`           Read TXT, PDF, DOCX     Python I/O, `pypdf`,
                                                  `python-docx`

  `url_reader`            Extract page text       `requests`,
                                                  BeautifulSoup
  -----------------------------------------------------------------------

## Technology

Python, Google Colab, Groq SDK, GPT-OSS 20B, `ddgs`, Requests,
BeautifulSoup, Open-Meteo, Frankfurter, Wikipedia API, Hugging Face
Inference, `pypdf`, `python-docx`, and Gradio.

## Run in Google Colab

1.  Open `GRIFF_AI_Agent.ipynb`.
2.  Add a Colab Secret named `GROQ_API_KEY` with your Groq API key and
    enable notebook access.
3.  For image generation, add `HF_TOKEN` with a Hugging Face access
    token and enable notebook access.
4.  Run notebook cells in order: install dependencies, initialise the
    client, define tools, register schemas, and define `griff_chat()`.
5.  Run the Gradio cell to launch the interface.

The model ID is `openai/gpt-oss-20b`. Never hard-code or commit API
keys.

## Memory commands

-   `/remember <fact>` --- save a fact in the JSON memory file.
-   `/memory` --- display saved facts.
-   `/forget` --- clear saved facts and reset conversation history.

The current file is stored under `/content` in Colab. It is temporary
runtime storage and may be lost when the runtime is deleted or reset.

## Hugging Face Agents Course connection

GRIFF implements the central tool-using agent pattern taught in
introductory agent material: the model chooses an action, a tool
executes it, the agent observes the result, and the model continues or
responds. This is a custom lightweight implementation, not a
reproduction of every course concept or a full agent framework.

