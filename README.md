# open-ai-agent

This project is for studying AI Agent.

I developed AI Agent manually using Open AI.

The main.ipynb is main file.

1. If message has 'tool_calls' which has information about functions to be executed, I append to memory.

2. Then, I execute tool_calls functions and also append result to memory.

3. Then, call AI again. AI Agent answer from memory containing results by tool_calls functions.

**This code is basic of many AI Agent frameworks.**

+) This project should have environment varialbes
OPENAI_API_KEY="{key}"
