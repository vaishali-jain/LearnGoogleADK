# What is Google ADK
Google Agent Development Kit (ADK) is an open-source framework from Google for building, testing, debugging, and deploying AI agents and multi-agent systems.
 It is available in Python, TypeScript, Go, Java, and Kotlin, and is designed to bring standard software engineering practices to agentic workflows.

 # Key features of Google ADK
- Multi-agent orchestration & workflows: Compose specialized teams of agents that delegate tasks dynamically or follow structured workflows (SequentialAgent, ParallelAgent, LoopAgent), plus graph-based workflows in ADK 2.0.
- Rich tool ecosystem: Use built-in tools (like Google Search), custom functions, agent-as-a-tool abstractions, MCP tools, APIs, and third-party libraries like LangChain.
- Session, state & memory management: Track conversation threads, scoped state (user:, app:, temp:), versioned artifacts, and cross-session memory, with context compaction and caching for long runs.
- Bidirectional streaming: Supports real-time text as well as native bidirectional audio and video streaming.
- Local dev UI, CLI & evaluation: Test and debug agents locally via terminal or a web playground (adk web) to inspect events, traces, and state, alongside built-in evaluation tools.
- Model & deployment flexibility: Works with Gemini and other models (e.g., via LiteLLM), and runs locally, in containers, on Cloud Run, Google Kubernetes Engine, or Vertex AI.

# Steps to Create and run your first agent using Google ADK on windows
- Create a folder LearnGoogleADK and open it in visual studio code
- Open the terminal in Visual studio code.
- Create virtual environment using below command. This will create .venv folder in the     LearnGoogleADK folder
- <span style="color: red;">python -m venv .venv</span>
- Add Readme.md file and add notes as you go along
- Activate the virtual environment: <span style="color: red;">.venv\scripts\activate</span>
- Install GoogleADK: 
- <span style="color: red;">pip install google-adk</span>
- Check ADK version using below command. if you get the version back that means ADK was installed successfully
-- <span style="color: red;">adk --version</span>
- Create Agent project: <span style="color: red;">adk create MyFirstBot</span>
- Choose a model for the root agent: gemini-3.5-flash 
- Select 1 for Choose model and hit enter
- Choose a backend: Google AI
-- Select 1 and hit enter
- Enter Google API key. If you don't have API Key? Create one in AI Studio: https://aistudio.google.com/apikey
- this adds the MyFirstBot folder. It contains 
## __init__.py file: This file is part of MyFirstBot package. It initializes the package and imports the agent module.
## agent.py file has the agent module that contains the core functionality of the bot, including its behavior and decision-making processes.
- Run the agent: <span style="color: red;">adk run  MyFirstBot</span>
Add a user prompt and get the response in the same terminal. Press Ctrl + c to exit the prompt
- Run the Web interface : <span style="color: red;">adk web</span>
- Once the application startup complete, Open the link mentioned like: http://127.0.0.1:8000 
ADK web interface opens up in the browser. We can give a prompt and get the response


-------------------------------------------------------------

# Session2: Create agent using Open AI models

- In the terminal window, type: adk create SecondBotUsingOpenAI
- For the Choose a model for the root agent:, Select Choose model : 3
- pip install litellm 
- in the .env file, add the OPENAI_API_key
- We also add the different model configurations using generate_content_config

from google.adk.agents.llm_agent import Agent
from google.adk.models.lite_llm import LiteLlm
from google.genai import types

root_agent = Agent(
    model=LiteLlm(model="openai/gpt-4o"), #model=MODEL_CLAUDE_SONNET
    name='root_agent',
    description='A helpful assistant for user questions.',
    instruction='Answer user questions to the best of your knowledge',
     generate_content_config=types.GenerateContentConfig(
            temperature=0.7,
            max_output_tokens=512
        )
)
