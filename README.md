Here’s a clean, copyable version for your `README.md` file.

````markdown
# Multi-Agent Systems with Google ADK (GENAI106)

A hands-on implementation of multi-agent AI workflows using the **Google Agent Development Kit (ADK)** and **Vertex AI (Gemini)**.

This project explores dynamic agent routing, shared session state, and workflow orchestration using Sequential, Loop, and Parallel agents.

## Project Structure

```text
adk_multiagent_systems/
├── parent_and_subagents/
│   ├── __init__.py
│   └── agent.py
├── workflow_agents/
│   ├── __init__.py
│   └── agent.py
├── movie_pitches/
├── callback_logging.py
├── requirements.txt
└── .gitignore
```

## Key Features

- Hierarchical parent and sub-agent routing
- Peer-to-peer agent transfers
- Shared session state
- Custom Python tools
- SequentialAgent workflows
- LoopAgent iterative refinement
- ParallelAgent concurrent execution
- Context-aware agent instructions

## Workflow Architecture

```text
User
 |
Greeter
 |
Film Concept Team (SequentialAgent)
 |
 +-- Writers Room (LoopAgent)
 |    +-- Researcher
 |    +-- Screenwriter
 |    +-- Critic
 |
 +-- Preproduction Team (ParallelAgent)
 |    +-- Box Office Researcher
 |    +-- Casting Agent
 |
 +-- File Writer
      |
      v
  Movie Pitch File
```

## Technologies Used

- Python
- Google ADK
- Gemini
- Vertex AI
- Google Cloud

## Workflow Agents

### SequentialAgent

Executes sub-agents in a predefined order.

Example  
Research → Writing → File Generation

### LoopAgent

Repeats a sequence of agents until a stopping condition or iteration limit is reached.

Example  
Research → Write → Review → Improve

### ParallelAgent

Runs independent sub-agents concurrently.

Example  
Casting Suggestions + Box Office Analysis

## Session State

Session state allows agents to share information across conversation turns.

The project explores

- `ToolContext` for accessing and updating state
- `output_key` for storing agent responses
- Instruction templates for using saved information

## Installation

Install the dependencies.

```bash
pip install -r requirements.txt
```

Configure your Google Cloud project and Gemini model for your environment before running the agents.

## Run the Agents

### Parent and Sub-Agents

```bash
adk run parent_and_subagents
```

### Workflow Agents

```bash
adk run workflow_agents
```

### ADK Web Interface

```bash
adk web
```

## Example Application

The Film Concept Team generates a movie pitch based on a historical figure.

The workflow

1. Researches the historical figure.
2. Creates a movie plot.
3. Reviews and improves the draft.
4. Generates casting suggestions.
5. Prepares a box office report.
6. Saves the final movie pitch.

## Learning Outcomes

- Understanding multi-agent architecture
- Implementing hierarchical agent routing
- Managing shared session state
- Building structured AI workflows
- Using iterative and concurrent agents
- Integrating tools with AI agents

## Author

**Navanitha V**  
AI & Data Science Undergraduate  
Python & AI/ML Developer

[LinkedIn](https://www.linkedin.com/in/navanitha-v/) | [GitHub](https://github.com/navanitha-v)

## Acknowledgement

Developed through the Google Cloud Skills Boost **Build Multi-Agent Systems with ADK (GENAI106)** lab.
````
