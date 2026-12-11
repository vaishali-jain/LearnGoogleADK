This UI is the Agent Development Kit (ADK) web interface, designed for building, testing, and debugging AI agents.

Here is a breakdown of the main sections and features visible on your screen:

1. Top Header Bar
Agent Selector (MyFirstBot): Lets you switch between different bot configurations or projects you are currently developing.
Session Controls (Hi i am vaishali / + New Session): Dropdown to view past chat histories or start a fresh test session.
Action Icons (Top Right):
Sun/Moon Icon: Toggles between Dark Mode and Light Mode.
Refresh Icon (↺): Reloads the session or state.
Three Dots (⋮): Opens additional settings or options.
2. Left Panel: Developer Debugger & Inspector
This panel helps developers inspect what is happening inside the agent's "brain" step-by-step.

Top Tabs:
Info (Selected): Displays the execution details of the current event/turn.
State: Displays the active session memory, context variables, and internal state.
Artifacts: Shows generated files, images, or media produced by the agent.
Evals: Allows running test suites and evaluation benchmarks to test agent performance.
Event Stepper (< > Event 6 of 6): Allows you to step backward/forward through every reasoning and execution step taken by the agent.
Invocation Menu (#3): Details specific API calls or sub-agent invocations.
Agent Graph Visualizer: Shows the active node execution (e.g., green box showing ✦ root_agent).
Far-Left Icon Toolbar:
Quick shortcuts for Viewing Info, Graph Flow, Input/Output logs, Metrics, Loop execution, and Code ({}).
3. Right Panel: Interactive Chat & Tracing
This is where you interact with the agent as an end-user while monitoring logs.

Filter Bar (Events, Traces, + Filter): Allows you to toggle trace logs on/off or filter debugging logs alongside the conversation turns (#4, #5, #6).
Chat Window: Displays user messages (blue bubbles on the right) and agent responses (green bot icon on the left).
Bottom Input Bar:
+ Icon: Attach files, images, or assets to send to the bot.
Text Field: Type your prompt/message.
Video & Phone Icons: Real-time voice/video streaming controls (for multimodal interaction).
Send Button (➤): Submits your input to the agent.  