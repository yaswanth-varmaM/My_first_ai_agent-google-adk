# My_first_ai_agent-google-adk
my 🤖first ai agent by using google-agent development kit


🚀 Setting Up and Running Your First AI Agent with Google ADK
Prerequisites:

*🖥️ VS Code installed.
*📂 A new file folder to house your project.

Steps=>
1.Create Project Folder:

* Firstly, create a new file folder on your system for your AI agent project.
Open in VS Code:

💻 Import (open) this newly created folder in VS Code.
Open New Terminal:

2.👨‍💻 In VS Code, open a new terminal (usually Terminal > New Terminal).
Install uv:

* ⬇️📦 In the terminal, run the command to install uv (a fast Python package installer and virtual environment manager):
* pip install uv
* Create Virtual Environment:

3.🌐⚙️ Use uv to create a virtual environment within your project folder:
* uv venv
* Activate Virtual Environment:

4.✅💡 Activate the newly created virtual environment. The command to do this will be displayed in your terminal after uv venv runs (it's typically something like source * *      .venv/bin/activate on macOS/Linux or .\.venv\Scripts\activate on Windows PowerShell).
Install Google ADK:

5.🤖✨ Install the Google Agent Development Kit using uv pip:
* uv pip install google-adk
* Note: This step might take some time to complete. ⏳
* Create Your First AI Agent:

6.➕🤖 Use the adk command to create a new agent project:
adk create my-first-ai-agent
* You will be prompted to make choices:
* 🧠 Choose Model 1 when prompted.
* 💾 Choose Backend 1 when prompted.
* Generate API Key:

7.🔑🔒 Follow the instructions provided in the terminal to create an API key (e.g., for Google Cloud/AI Studio).
* Paste API Key/URL:

8.📋🔗 Paste the generated API key or its corresponding URL into the terminal as instructed.
* Run ADK Web Command:

9.▶️🌐 Finally, run the adk web command to start the agent's web interface:
* adk web
=>  Outcome: The server will start, typically on a local host, and provide you with an http link (e.g., http://localhost:8000) to access the web page of your newly created AI agent. 🎉🔗
