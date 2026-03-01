# AI-Trader Reproducibility Project (DeepSeek Version)

This repository modifies the original AI-Trader framework to run seamlessly with the `deepseek-chat` API.

## Installation & Setup
1. Clone the repository and install dependencies: 
   `pip install -r requirements.txt`
2. Create a `.env` file in the root directory and add your API key:
   `OPENAI_API_BASE=https://api.deepseek.com/v1`
   `OPENAI_API_KEY=your_deepseek_key_here`

## How to Run
Unlike the original repository, the background MCP services must be initialized in a separate terminal before running the main agent.
1. **Terminal 1 (Start MCP tools):** `python agent_tools/start_mcp_services.py`
2. **Terminal 2 (Run main agent):** `python main.py`

## Core Modifications
- Fixed hardcoded microservice port conflicts (e.g., Search service and Crypto service).
- Added string manipulation `.split(" ")[0]` to timestamp parsing to resolve `unconverted data remains` crashes.
- Reconfigured `default_config.json` to bypass legacy model constraints and strictly utilize `deepseek-chat`.
