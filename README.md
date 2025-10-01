
# Azure AI Agent Demo

This project demonstrates how to build a simple AI Agent using the Azure AI Foundry Agent Service in Python.
The agent uploads a dataset (data.txt), uses the integrated Code Interpreter Tool to run dynamic Python code, and responds to user prompts with analyses and visualizations.

---

## ✅ Features

- Loads and analyzes a local data.txt file.
- Uses the Code Interpreter Tool to execute Python dynamically.
- Creates an AI agent with custom instructions.
- Interactive user prompts via command line.
- Stateful conversation with history tracking.
- Automatic cleanup of agents and threads.

---

## 🔧 Requirements

- Python 3.9+
- An Azure subscription with access to Azure AI Foundry
- A deployed GPT-4o model in your Azure AI Foundry project

---

## 📁 Project Structure
```
.
├── agent.py            # Main application file
├── data.txt            # Example dataset to analyze
├── requirements.txt    # Python dependencies
├── .env                # Configuration file with project settings
```
---

## Setup

### 1. Clone the repository
```
git clone <your-repo-url>
cd <project-folder>
```

### 2. Create and activate a virtual environment
```
python -m venv labenv
```

# On Windows PowerShell
```
./labenv/Scripts/Activate.ps1
```
# On macOS/Linux
```
source labenv/bin/activate
```

### 3. Install dependencies
```
pip install -r requirements.txt
```

### 4. Configure environment variables

Create or edit a .env file with the following:

```
PROJECT_ENDPOINT="your_project_endpoint_here"
MODEL_DEPLOYMENT_NAME="your_model"
```

Replace the placeholder values with your Azure AI Foundry project details.

---

## Run the Application

1. Sign in to Azure (required even in Cloud Shell):
```
az login
```
2. Start the agent:
```
python agent.py
```
3. When the data is displayed, enter prompts such as:

What's the category with the highest cost?

You can also request visualizations or statistical calculations, for example:

Create a text-based bar chart showing cost by category
What's the standard deviation of cost?

Type quit to end the session.

---

## 🗂️ Conversation Log

At the end of the run, the app prints the full conversation history in chronological order.
