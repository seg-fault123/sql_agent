# Intelligent SQL Agent with Natural Language Processing

An AI-powered database query agent that converts natural language questions into SQL queries and executes them safely. Built using LangChain, LangGraph, and HuggingFace LLMs.

## 🌟 Features

- **Natural Language to SQL**: Convert plain English questions into syntactically correct SQL queries
- **Intelligent Schema Discovery**: Automatically explores database structure and relationships
- **Query Validation & Error Recovery**: Built-in query checking with automatic error correction
- **Multi-Step Reasoning**: Orchestrated workflow for complex database interactions
- **Safety First**: Prevents dangerous operations (INSERT/UPDATE/DELETE) and limits query scope
- **Conversational Interface**: Maintains context across multiple queries

## 🏗️ Architecture

The agent uses a state-based workflow with the following components:

```mermaid
graph TD
    A[User Query] --> B[List Tables]
    B --> C[Get Schema]
    C --> D[Generate Query]
    D --> E{Valid Query?}
    E -->|No| F[Check & Fix Query]
    F --> G[Execute Query]
    E -->|Yes| G
    G --> H[Return Results]
```

### Core Components

- **LLM Integration**: Meta-Llama-3.1-8B-Instruct via HuggingFace
- **Database Toolkit**: SQL schema introspection and query execution
- **State Management**: LangGraph for workflow orchestration
- **Safety Layer**: Query validation and operation restrictions



## 💡 Example Queries

The agent can handle various types of database questions:

- **Aggregations**: "What's the average track length by genre?"
- **Joins**: "Show me artists with the most albums"
- **Filtering**: "Find all rock songs longer than 5 minutes"
- **Rankings**: "Top 10 customers by total purchases"

## 🛡️ Safety Features

- **Query Validation**: Automatic syntax and logic checking
- **Operation Restrictions**: Blocks INSERT, UPDATE, DELETE, DROP operations
- **Result Limiting**: Automatically limits results to prevent overwhelming responses
- **Error Recovery**: Automatic query rewriting on execution failures

## 🔧 Configuration

### System Prompt Customization

```python
system_prompt = """
You are an agent designed to interact with a SQL database.
Given an input question, create a syntactically correct {dialect} query to run,
then look at the results and return the answer.

- Always limit queries to at most {top_k} results
- Double check queries before executing
- No DML statements allowed
- Always explore table structure first
"""
```





## 🙏 Acknowledgments

- [LangChain](https://github.com/langchain-ai/langchain) for the framework
- [HuggingFace](https://huggingface.co/) for model hosting
- [Meta](https://ai.meta.com/) for the Llama model
- [Chinook Database](https://github.com/lerocha/chinook-database) for sample data