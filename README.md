# 📊 Automated Data Analyst (Agentic AI)

An intermediate-level Agentic AI system that transforms raw, messy CSV data into polished insights. Unlike static scripts, this agent uses a **Reason-Action (ReAct) loop** to autonomously write code, fix errors, generate visualizations, and narrate the "story" hidden in your data.

---

## 🌟 Overview
The **Automated Data Analyst** is designed to bridge the gap between raw data and decision-making. By leveraging LLMs (Large Language Models), the agent acts as a virtual data scientist that:
1.  **Explores:** Understands the schema and identifies data quality issues.
2.  **Cleans:** Writes and executes Python code to handle nulls, outliers, and formatting.
3.  **Visualizes:** Selects the best charts to represent trends and correlations.
4.  **Interprets:** Provides a natural language summary of what the data actually means.

## 🧠 The Agentic Loop
This project implements a self-correcting workflow:
*   **Step 1: Input** → User provides a CSV file.
*   **Step 2: Analysis** → Agent inspects columns and proposes a "Cleaning & Analysis Plan."
*   **Step 3: Execution** → Agent writes Python code (Pandas/Seaborn).
*   **Step 4: Validation** → If the code fails, the agent reads the error traceback and fixes its own code automatically.
*   **Step 5: Synthesis** → Agent looks at the final charts and statistics to write a summary report.

---

## 🛠️ Tech Stack
*   **Language:** Python 3.10+
*   **AI Orchestration:** [LangChain](https://www.langchain.com/) / [LangGraph](https://www.langchain.com/langgraph)
*   **LLM:** OpenAI GPT-4o / Gemini 1.5 Pro
*   **Data Processing:** Pandas, NumPy
*   **Visualization:** Matplotlib, Seaborn
*   **Environment:** Dotenv for API key management

---

## 📂 Project Structure
```text
automated-data-analyst/
├── data/                 # Raw and processed CSV files
├── output/               # Generated .png charts and .md reports
├── src/
│   ├── main.py           # Entry point for the application
│   ├── agent.py          # LLM Brain and Prompt logic
│   ├── tools.py          # Custom Python execution & file tools
│   └── utils.py          # Helper functions
├── .env                  # API keys (Keep private!)
├── .gitignore            # Files to exclude from Git
├── requirements.txt      # Project dependencies
└── README.md             # Project documentation
```
