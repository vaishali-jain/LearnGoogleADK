LiteLLM is an open-source Python library and AI gateway (LLM proxy) that acts as a unified translation layer for over 100 Large Language Models. It standardizes inputs and outputs across different model providers (such as OpenAI, Anthropic, AWS Bedrock, Cohere, and local servers like Ollama) into a single, OpenAI-compatible API format. 
[1] (https://adk.dev/agents/models/litellm/), 
[2] (https://dev.to/omerberatsezer/agent-with-memory-builtin-search-litellm-using-google-agent-development-kit-gemini-fast-api-3n1l), [3] (https://www.litellm.ai/)
In the context of Google ADK (Agent Development Kit), LiteLLM serves as the official model connector that makes ADK model-agnostic.
 While ADK natively supports Google Gemini models via simple string names, LiteLLM allows you to power ADK agents with non-Gemini, third-party, or locally hosted models without rewriting your agent logic or tool definitions. [1] (https://www.youtube.com/watch?v=Way9wO7j_Rk), [2] (https://docs.litellm.ai/docs/projects/Google%20ADK), [3] (https://medium.com/@viplav.fauzdar/building-a-local-ai-agent-with-google-adk-litellm-and-ollama-6e907e2db268), [4] (https://adk.dev/agents/models/litellm/)
 
Key Ways LiteLLM is Used in Google ADK

• Multi-Provider Support. You can plug models from OpenAI, Anthropic, Mistral, DeepSeek, or AWS Bedrock directly into an ADK LlmAgent. This enables multi-agent workflows where different sub-agents use the best model for their specific task (e.g., Gemini for search, Claude for writing, and GPT for coding). [1] (https://www.youtube.com/watch?v=Dg7laIcb1I8), [2] (https://adk.dev/agents/models/litellm/), [3] (https://www.youtube.com/watch?v=Way9wO7j_Rk), [4] (https://dev.to/omerberatsezer/agent-with-memory-builtin-search-litellm-using-google-agent-development-kit-gemini-fast-api-3n1l)
• Local and Self-Hosted Models. By pointing LiteLLM to local inference servers like Ollama or vLLM, you can run open-weight models (such as Llama or Gemma) completely offline inside ADK. [1] (https://www.reddit.com/r/LLMDevs/comments/1ongvsx/litellm_google_adk_example/), [2] (https://adk.dev/agents/models/litellm/), [3] (https://medium.com/@viplav.fauzdar/building-a-local-ai-agent-with-google-adk-litellm-and-ollama-6e907e2db268)
• Centralized Enterprise Governance (LiteLLM Proxy). Instead of giving every agent direct API keys to external providers, you can route ADK traffic through a centralized LiteLLM Proxy. This provides unified authentication, spend tracking, rate limiting, and fallback routing across teams. [1] (https://docs.litellm.ai/docs/tutorials/google_adk), [2] (https://www.linkedin.com/posts/imasingh87_ai-agenticai-googleadk-activity-7350172135782281216-EvD8), [3] (https://www.litellm.ai/)
• Preserving Provider-Specific Features. ADK's built-in LiteLlm wrapper automatically translates complex payload structures—such as tool/function calling schemas and Anthropic Claude's multi-turn "thinking blocks"—so they work seamlessly inside ADK's session and runner lifecycle. [1] (https://medium.com/@viplav.fauzdar/building-a-local-ai-agent-with-google-adk-litellm-and-ollama-6e907e2db268), [2] (https://adk.dev/agents/models/litellm/)

How to Implement It in ADK

To use a non-Gemini model, import the LiteLlm wrapper class from google.adk.models.lite_llm and pass it to your agent's model parameter using LiteLLM's <provider>/<model_name> naming convention: [1] (https://adk.dev/agents/models/litellm/)
python
from google.adk.agents import LlmAgent
from google.adk.models.lite_llm import LiteLlm

# 1. Using a hosted third-party model (requires OPENAI_API_KEY in env)
openai_agent = LlmAgent(
    name="openai_assistant",
    model=LiteLlm(model="openai/gpt-4o"),
    instruction="You are a helpful assistant.",
)

# 2. Using a local model via Ollama
local_agent = LlmAgent(
    name="local_assistant",
    model=LiteLlm(model="ollama/llama3.2"),
    instruction="You are a local offline assistant.",
)
Use code with caution.
(Note: If you are using a centralized LiteLLM Proxy server rather than direct provider keys, set LITELLM_PROXY_API_BASE, LITELLM_PROXY_API_KEY, and litellm.use_litellm_proxy = True in your environment.) [1] (https://docs.litellm.ai/docs/tutorials/google_adk)
If you're setting this up right now, let me know:
• Which model provider (OpenAI, Anthropic, Ollama, or a LiteLLM Proxy) you want to connect
• Whether you need tool calling or multi-agent orchestration
I can share a complete, runnable configuration for your setup.
