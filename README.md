Week 5 – Day 2: Gemini API Resilience, Async Concurrency & Function Calling

A Python project using the Google GenAI SDK (google-genai) and gemini-3.5-flash-lite to demonstrate production patterns for LLM applications:

Exponential Backoff & Retry Policies (tenacity) for transient 429 and 5xx errors while failing fast on 400/401.

Asynchronous & Concurrent Execution (client.aio, asyncio.gather, asyncio.Semaphore, tqdm.asyncio) with partial-failure isolation (return_exceptions=True).

Function Calling / Tool Use with structured tool schemas, local tool execution, and a reusable multi-round tool-calling loop.

Project Structure

week5_day2_llm_app/
├── first_half/
│   ├── task1_retries.py         # Tenacity exponential backoff & retry rules (429/5xx vs 400/401)
│   └── task2_async_gather.py    # Sequential vs. concurrent async Gemini calls with Semaphore(3) & tqdm
├── second_half/
│   ├── task1_first_tool.py      # Single-turn get_weather(city) function calling & response flow
│   └── task2_tool_loop.py       # Multi-tool loop (max 5 rounds) + vague vs. specific schema bonus
├── .env                         # API key and model configuration (ignored by Git)
├── .gitignore
└── README.md


Prerequisites

Python 3.10+

A valid Google Gemini API key (GEMINI_API_KEY)

Setup & Installation

Navigate to the project directory

cd week5_day2_llm_app


Create and activate a virtual environment

python -m venv .venv
# Linux / macOS / Git Bash:
source .venv/bin/activate
# Windows PowerShell:
.venv\Scripts\Activate.ps1


Install required packages

pip install google-genai tenacity tqdm python-dotenv


Configure .env
Create a .env file in the root of week5_day2_llm_app:

GEMINI_API_KEY=your_gemini_api_key_here
GEMINI_MODEL=gemini-3.5-flash-lite


Running the Tasks

First Half: Rate Limits, Retries & Async Concurrency

Task 1 – Rate Limits and Retries
Simulates 429 retries with exponential backoff (min=1, max=20, up to 5 attempts), verifies 400/401 do not retry, and prints an explanation of backoff and jitter:

python first_half/task1_retries.py


Task 2 – Async and Parallel Calls
Compares sequential vs. concurrent execution across 10 prompts with asyncio.Semaphore(3), handles a simulated failure via return_exceptions=True, displays a tqdm progress bar, and prints a question | status | time summary table:

python first_half/task2_async_gather.py


Second Half: Function Calling & Tool Loop

Task 1 – First Tool Call
Sends "Is it raining in Chennai?" with the get_weather(city) tool declaration, executes the local lookup, passes the function_response back to Gemini for the final answer, and explains why models do not execute functions directly:

python second_half/task1_first_tool.py


Task 2 – Reusable Tool Loop & Bonus Comparison
Runs a reusable loop (up to 5 rounds) across 5 test prompts using get_order_status, get_customer, and calculate_discount, prints the full conversation history, and demonstrates vague vs. specific tool descriptions:

python second_half/task2_tool_loop.py
