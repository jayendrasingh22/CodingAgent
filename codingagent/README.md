Mini Coding Agent

A small command-line coding agent that fixes simple bugs in a C++ project. You describe the bug in plain English, and an LLM (via Groq) uses a few tools to find the faulty line and replace it. The agent then compiles and runs the code so you can see whether the fix worked.

It is built in plain Python with no agent framework (no LangGraph), so the whole loop is easy to read and follow.

How it works
You describe the bug in plain English at the CLI prompt.
The LLM decides which tools to call to locate the bug.
The LLM edits the faulty line using the replace_line tool.
The agent compiles the project with g++, runs it, and prints the output.
If compilation fails, the agent starts the next attempt. If it compiles, you confirm whether the bug is fixed.
After 3 failed attempts, the agent prints that it cannot solve the bug and restores the files to their original state.

Every tool call is printed at each step, so you can follow the agent's flow from start to finish.

Tools
Tool	What it does
search_files	Lists the files that look related to the bug
search_in_file	Finds the relevant lines in a file and returns their line numbers
replace_line	Replaces one line in a file with a new line
Requirements
Python and uv
g++ available on your PATH
A Groq API key
Setup
bash
git clone https://github.com/jayendrasingh22/CodingAgent.git
cd CodingAgent/codingagent
export GROQ_API_KEY="your-key-here"   # on Windows PowerShell: $env:GROQ_API_KEY="your-key-here"

Never commit your API key to GitHub. Keep it in an environment variable.

Usage
bash
uv run main.py                  # works on the cpp_project/ folder
uv run main.py some/other/dir   # works on a different folder

To try it:

Open the C++ file in cpp_project/ and introduce a bug on purpose, for example by changing a condition or an operator.
Run the agent. It asks you for the bug.
Describe the bug in simple English, for example: isPrime(7) prints 0 but should print 1.
Watch the tool calls, then confirm whether the fix worked.

The sample C++ file prints each function's result next to the expected answer, so a broken function is easy to spot.

Limitations
Built for simple bugs in C++ projects compiled with g++.
A successful compile does not prove the bug is fixed, so the agent asks you to confirm.
At most 3 attempts per bug.
No automated tests yet.
