# Smart Research and Task Agent

## Project Overview

The Smart Research and Task Agent is an AI-powered research assistant developed using LangGraph. It focuses on Health and Fitness and can search for recent information, explain concepts, perform calculations, retrieve date and time information, and manage research notes.

The system uses a custom LangGraph StateGraph workflow to plan tasks, select appropriate tools, execute multiple tools, and generate helpful responses.

## Technologies Used

- Python
- LangGraph
- Groq LLM
- Tavily Search API
- Wikipedia API
- SQLite
- Google Colab

## Features

The agent includes six main tools:

### 1. Tavily Search
Searches for recent Health and Fitness research and news, including source links.

### 2. Wikipedia Search
Retrieves background information and explanations of Health and Fitness concepts.

### 3. Safe Calculator
Performs mathematical calculations using Python AST-based expression validation instead of unrestricted eval().

### 4. Date and Time
Provides the current date, time, and day for different time zones.

### 5. Notes Manager
Allows users to save, list, search, and delete research notes. Approval is required before saving or deleting notes.

### 6. Custom Health and Fitness Calculator
Calculates Body Mass Index (BMI), identifies the corresponding adult BMI category, and provides a healthy BMI weight range.

## LangGraph Architecture

The project uses a custom StateGraph with:

- Custom AgentState
- Planner node
- Tool execution node
- Conditional routing
- Final response node
- SQLite persistent checkpointer
- Separate conversation thread IDs
- User approval using LangGraph interrupts
- Tool error handling and retry limits
- Streaming workflow updates

## Challenge Scenario

The agent can complete a multi-step research task in one conversation:

1. Search for the latest Health and Fitness research.
2. Explain an important concept using Wikipedia.
3. Calculate the days remaining until the end of the month.
4. Generate a research summary.
5. Request user approval before saving the summary in Notes Manager.

## Installation

Install the required packages:

```bash
pip install -U langgraph langchain-core langchain-groq tavily-python wikipedia langgraph-checkpoint-sqlite
```

## API Configuration

The project requires:

- Groq API key
- Tavily API key

In Google Colab, configure these keys using Colab Secrets.

Use the secret names:

- GROQ
- TAVILY

Never publish API keys or credentials in the repository.

## Running the Project

1. Open the uploaded Google Colab notebook.
2. Install the required dependencies.
3. Configure the Groq and Tavily API keys.
4. Mount Google Drive and initialize the project directory.
5. Run the notebook cells in order.
6. Test the individual tools.
7. Execute the LangGraph workflow.
8. Try the multi-tool challenge scenario.

## Project File

`Smart_Research_Task_Agent.ipynb`

The notebook contains the implementation, tool definitions, LangGraph workflow, and testing examples.

## Error Handling and Safety

- Tool execution has a maximum of two attempts.
- Tool errors are handled without crashing the workflow.
- Notes cannot be saved or deleted without user approval.
- Calculator expressions are validated before execution.
- BMI is presented as a screening measure, not a medical diagnosis.

## Future Improvements

- Streamlit web interface.
- Improved conversational memory.
- Conversation summarization integrated with follow-up questions.

## Author

Developed as an AI Agent coursework project.
