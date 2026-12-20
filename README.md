# 🧠 Tool-Using AI Agent

## 📌 Project Description

This project implements an intelligent AI agent using LangGraph that can understand user queries, make decisions, and dynamically select appropriate tools to complete tasks.

The agent follows a ReAct (Reasoning and Acting) approach, enabling it to reason about user requests and interact with external tools such as a Calculator and Document Search to provide relevant and accurate responses.

---

## ✨ Features

- Intelligent query understanding and processing
- Agent-based decision-making and reasoning
- ReAct architecture (Reasoning + Acting)
- Calculator tool for performing mathematical operations
- Document Search tool for retrieving relevant information
- Dynamic tool selection based on user queries
- Integration with Large Language Models (LLMs)
- Graph-based workflow orchestration using LangGraph
- Context-aware response generation

---

## 📸 Screenshots

### 🧠 AI Agent Workflow
![Agent Workflow](images/agent_workflow.png)

### 🧮 Calculator Tool Execution
![Calculator Tool](images/calculator_tool.png)

### 📄 Document Search
![Document Search](images/document_search.png)

### 🤖 Agent Response
![Agent Response](images/agent_response.png)

---

## 🛠️ Tech Stack

- Python
- LangChain
- LangGraph
- Groq API
- FAISS Vector Database
- ReAct Architecture
- Google Colab

---

## 📊 Project Workflow

1. Initialize the LLM using the Groq API.
2. Define the available tools (Calculator and Document Search).
3. Configure the agent state and graph structure using LangGraph.
4. Receive and process the user's query.
5. Analyze the query and determine the appropriate action.
6. Select the relevant tool based on the query.
7. Execute the selected tool.
8. Retrieve the tool output and pass it back to the agent.
9. Generate the final response based on the reasoning and tool results.

---

## 📈 Results

Successfully developed a tool-using AI agent capable of dynamically selecting and executing tools based on user queries. The agent can perform mathematical calculations, retrieve information from documents, and generate relevant responses through an LLM-powered reasoning workflow.

---

## ⚙️ Installation & Setup

```bash
git clone https://github.com/nayanasharma7124/Tool-Using-AI-Agent.git

cd Tool-Using-AI-Agent

pip install -r requirements.txt
```

Configure your Groq API key before running the application.

