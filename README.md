# Research Agent

A multi-agent research system built with the [Claude Agent SDK](https://github.com/anthropics/claude-agent-sdk-demos). Coordinates specialized agents to conduct comprehensive research and generate PDF reports with data visualizations.

## Architecture

```
Lead Agent (Coordinator)
├── Researcher Agents (2-4, parallel) → Web search, save notes
├── Data Analyst Agent → Extract metrics, generate charts
└── Report Writer Agent → Create PDF reports with visuals
```

**Lead Agent** orchestrates the workflow by breaking requests into subtopics, then spawning parallel Researcher subagents. A Data Analyst extracts metrics and creates charts, while a Report Writer compiles everything into PDF reports.

## Setup

```bash
# Install dependencies
pip install -e .

# Set your API key
cp .env.example .env
# Edit .env with your ANTHROPIC_API_KEY
```

## Usage

```bash
python -m research_agent.agent
```

### Slash Commands

| Command | Description |
|---------|-------------|
| `/research <topic>` | Start a focused research session |
| `/competitive-analysis <company>` | Analyze companies or products |
| `/market-trends <industry>` | Research industry trends |
| `/fact-check <claim>` | Verify claims and statements |
| `/summarize` | Summarize all current research findings |

## Output Structure

```
files/
├── research_notes/     # Markdown files from researchers
├── data/               # Data summaries from analyst
├── charts/             # PNG visualizations
└── reports/            # Final PDF reports

logs/
└── session_YYYYMMDD_HHMMSS/
    ├── transcript.txt      # Human-readable conversation log
    └── tool_calls.jsonl    # Structured tool usage log
```

## How It Works

1. User submits a research topic
2. Lead agent breaks it into 2-4 subtopics
3. Researcher subagents search the web in parallel
4. Data analyst extracts metrics and generates charts
5. Report writer creates a professional PDF report
6. All agent activity is tracked via SDK hooks
