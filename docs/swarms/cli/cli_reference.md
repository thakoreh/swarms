# Swarms CLI Reference

The Swarms CLI is a comprehensive command-line interface for managing and executing Swarms agents and multi-agent architectures. This reference documents all available commands, arguments, and features.

## What's New

The CLI has been updated with several improvements:

- **Compact Claude Code-style header**: Displays version, active provider detection, current directory, and rotating startup tips
- **Simplified color scheme**: Clean red/white theme for better readability
- **Plain-text help output**: Replaces rich-formatted help with argparse-style help for better compatibility
- **Enhanced chat command**: Persistent chat loop with exit commands (`exit`, `quit`, `bye`, `q`)
- **New default model**: Default model updated to `gpt-4.1` for agents, `claude-sonnet-4-5` for chat
- **Bash command security**: Guardrails for autonomous agents to prevent dangerous commands
- **Dynamic model detection**: Automatically detects available API keys and active providers

## Table of Contents

- [Installation](#installation)
- [Basic Usage](#basic-usage)
- [Commands Reference](#commands-reference)
- [Global Arguments](#global-arguments)
- [Command-Specific Arguments](#command-specific-arguments)
  - [run-agents Command](#run-agents-command)
  - [load-markdown Command](#load-markdown-command)
  - [agent Command](#agent-command)
  - [chat Command](#chat-command)
  - [autoswarm Command](#autoswarm-command)
  - [setup-check Command](#setup-check-command)
  - [llm-council Command](#llm-council-command)
  - [heavy-swarm Command](#heavy-swarm-command)
- [Error Handling](#error-handling)
- [Examples](#examples)
- [Configuration](#configuration)
- [Advanced Features](#advanced-features)
- [Security](#security)
- [Troubleshooting](#troubleshooting)
- [Integration](#integration)
- [Performance Considerations](#performance-considerations)
- [Command Quick Reference](#command-quick-reference)
- [Support](#support)


## Installation

The CLI is included with the Swarms package installation:

```bash
pip install swarms
```

## Basic Usage

```bash
swarms <command> [options]
```

### CLI Header

When you run any swarms command, you'll see a compact Claude Code-style header that displays:

- **Version**: Current Swarms version
- **Active Provider**: Detected API keys (e.g., "OpenAI · Multi-Agent Framework" or "No API key found — run swarms setup-check")
- **Current Directory**: Your working directory (with `~` for home)
- **GitHub Link**: https://github.com/kyegomez/swarms
- **Rotating Tip**: Random helpful command tip on each run

Example header:
```
▄     ▄   Swarms  v8.1.1
▀█████▀   OpenAI +2 more · Multi-Agent Framework
█▀███▀█   ~/projects/my-app
███████   https://github.com/kyegomez/swarms
▀█   █▀
 ⚡  swarms chat — interactive autonomous agent
```

### Provider Detection

The CLI automatically detects active AI providers based on environment variables:
- `OPENAI_API_KEY` → OpenAI
- `ANTHROPIC_API_KEY` → Anthropic
- `GROQ_API_KEY` → Groq
- `GOOGLE_API_KEY` → Google
- `COHERE_API_KEY` → Cohere
- `MISTRAL_API_KEY` → Mistral
- `TOGETHER_API_KEY` → Together AI

If no API keys are found, the header will prompt you to run `swarms setup-check`.

## Commands Reference

### Core Commands

| Command | Description | Required Arguments |
|---------|-------------|-------------------|
| `onboarding` | Start interactive onboarding process | None |
| `help` | Display help message with command reference | None |
| `get-api-key` | Open API key portal in browser | None |
| `check-login` | Verify login status and initialize cache | None |
| `run-agents` | Execute agents from YAML configuration | `--yaml-file` |
| `load-markdown` | Load agents from markdown files | `--markdown-path` |
| `agent` | Create and run custom agent | `--name`, `--description`, `--system-prompt` |
| `chat` | Start interactive chat agent with persistent loop | None |
| `upgrade` | Update Swarms to latest version | None |
| `autoswarm` | Generate and execute autonomous swarm | `--task`, `--model` |
| `setup-check` | Run comprehensive environment setup check | None |
| `llm-council` | Run LLM Council with multiple agents collaborating on a task | `--task` |
| `heavy-swarm` | Run HeavySwarm with specialized agents for complex task analysis | `--task` |

**Note:** The `features` command has been removed. Use `swarms --help` to see all available commands.

## Global Arguments

All commands support these global options:

| Argument | Type | Default | Description |
|----------|------|---------|-------------|
| `--verbose` | `bool` | `False` | Enable verbose output |
| `--help`, `-h` | `bool` | `False` | Show help message |

## Command-Specific Arguments

### `run-agents` Command

Execute agents from YAML configuration files.

```bash
python -m swarms.cli.main run-agents [options]
```

| Argument | Type | Default | Required | Description |
|----------|------|---------|----------|-------------|
| `--yaml-file` | `str` | `"agents.yaml"` | No | Path to YAML configuration file |

**Example:**
```bash
swarms run-agents --yaml-file my_agents.yaml
```

### `load-markdown` Command

Load agents from markdown files with YAML frontmatter.

```bash
python -m swarms.cli.main load-markdown [options]
```

| Argument | Type | Default | Required | Description |
|----------|------|---------|----------|-------------|
| `--markdown-path` | `str` | `None` | **Yes** | Path to markdown file or directory |
| `--concurrent` | `bool` | `True` | No | Enable concurrent processing for multiple files |

**Example:**
```bash
swarms load-markdown --markdown-path ./agents/ --concurrent
```

### `agent` Command

Create and run a custom agent with specified parameters.

```bash
swarms agent [options]
```

#### Required Arguments

| Argument | Type | Description |
|----------|------|-------------|
| `--name` | `str` | Name of the custom agent |
| `--description` | `str` | Description of the custom agent |
| `--system-prompt` | `str` | System prompt for the custom agent (required unless `--marketplace-prompt-id` is provided) |

#### Optional Arguments

| Argument | Type | Default | Description |
|----------|------|---------|-------------|
| `--task` | `str` | `None` | Task for the custom agent to execute (optional - if not provided, agent is created in interactive mode) |
| `--model-name` | `str` | `"gpt-4.1"` | Model name for the custom agent (e.g., `gpt-4.1`, `claude-sonnet-4-5`, `claude-opus-4-6`, `gpt-4o`) |
| `--temperature` | `float` | `None` | Temperature setting (0.0-2.0) |
| `--max-loops` | `str` | `None` | Maximum number of loops for the agent (integer or `"auto"` for autonomous loops) |
| `--auto-generate-prompt` | `bool` | `False` | Enable auto-generation of prompts |
| `--dynamic-temperature-enabled` | `bool` | `False` | Enable dynamic temperature adjustment |
| `--dynamic-context-window` | `bool` | `False` | Enable dynamic context window |
| `--output-type` | `str` | `None` | Output type (e.g., 'str', 'json') |
| `--verbose` | `bool` | `False` | Enable verbose mode for the agent |
| `--streaming-on` | `bool` | `False` | Enable streaming mode for the agent |
| `--context-length` | `int` | `None` | Context length for the agent |
| `--retry-attempts` | `int` | `None` | Number of retry attempts for the agent |
| `--return-step-meta` | `bool` | `False` | Return step metadata from the agent |
| `--dashboard` | `bool` | `False` | Enable dashboard for the agent |
| `--autosave` | `bool` | `False` | Enable autosave for the agent |
| `--saved-state-path` | `str` | `None` | Path for saving agent state |
| `--user-name` | `str` | `None` | Username for the agent |
| `--mcp-url` | `str` | `None` | MCP URL for the agent |
| `--marketplace-prompt-id` | `str` | `None` | Fetch system prompt from Swarms marketplace |
| `--interactive` | `bool` | `True` | Enable interactive mode (default: True) |
| `--no-interactive` | `bool` | `False` | Disable interactive mode |

**Example:**
```bash
# Create and run an agent with a specific task
swarms agent \
  --name "Trading Agent" \
  --description "Advanced trading agent for market analysis" \
  --system-prompt "You are an expert trader..." \
  --task "Analyze market trends for AAPL" \
  --model-name "gpt-4.1" \
  --temperature 0.1 \
  --max-loops 5

# Create an agent in interactive mode (no initial task)
swarms agent \
  --name "Research Agent" \
  --description "AI research assistant" \
  --system-prompt "You are a research assistant..."

# Use autonomous loops with auto max_loops
swarms agent \
  --name "Auto Agent" \
  --description "Self-managing agent" \
  --system-prompt "You are an autonomous agent..." \
  --task "Research the latest AI developments" \
  --max-loops auto
```

### `chat` Command

Start an interactive chat agent with a persistent chat loop. This command provides a conversational interface where you can interact with an agent continuously.

```bash
swarms chat [options]
```

#### Optional Arguments

| Argument | Type | Default | Description |
|----------|------|---------|-------------|
| `--name` | `str` | `"Swarms Agent"` | Name of the chat agent |
| `--description` | `str` | `"A Swarms agent that can chat with the user."` | Description of the chat agent |
| `--system-prompt` | `str` | `None` | Custom system prompt for the agent |
| `--model-name` | `str` | `"claude-sonnet-4-5"` | Model name (e.g., `claude-sonnet-4-5`, `claude-opus-4-6`, `gpt-4o`, `gemini/gemini-2.0-flash`) |
| `--task` | `str` | `None` | Initial task to start the conversation |

#### Chat Features

- **Persistent chat loop**: Continues conversation until you type an exit command
- **Exit commands**: Type `exit`, `quit`, `bye`, or `q` to end the session
- **Dynamic context**: Automatically maintains conversation context
- **Dynamic temperature**: Adjusts temperature for optimal responses
- **Autonomous loops**: Uses `max_loops="auto"` for each message

**Examples:**
```bash
# Start interactive chat with default settings
swarms chat

# Use a specific model
swarms chat --model-name claude-opus-4-6

# Use GPT-4o
swarms chat --model-name gpt-4o

# Use Gemini
swarms chat --model-name gemini/gemini-2.0-flash

# Start with an initial task
swarms chat --task "Help me plan my day"

# Custom agent with specific model
swarms chat \
  --name "Code Assistant" \
  --description "Helpful coding assistant" \
  --model-name claude-opus-4-6
```

**Sample Chat Session:**
```
$ swarms chat

Swarms Agent  (claude-sonnet-4-5)
  Switch model:  swarms chat --model-name claude-sonnet-4-5  ·  other options: claude-opus-4-6, gpt-4o, gemini/gemini-2.0-flash

You ❯ Hello! Can you help me with Python?

[Agent responds...]

You ❯ Great! Can you show me an example?

[Agent responds...]

You ❯ exit
Exiting chat session.
```

### `autoswarm` Command

Generate and execute an autonomous swarm configuration.

```bash
swarms autoswarm [options]
```

| Argument | Type | Default | Required | Description |
|----------|------|---------|----------|-------------|
| `--task` | `str` | `None` | **Yes** | Task description for the swarm |
| `--model` | `str` | `None` | **Yes** | Model name to use for the swarm |

**Example:**

```bash
swarms autoswarm --task "analyze this data" --model "gpt-4"
```

### `setup-check` Command

Run a comprehensive environment setup check to verify your Swarms installation and configuration.

```bash
swarms setup-check [--verbose]
```

**Arguments:**
- `--verbose`: Enable detailed debug output showing version detection methods

This command performs the following checks:
- **Python Version**: Verifies Python 3.10+ compatibility
- **Swarms Version**: Checks current version and compares with latest available
- **API Keys**: Verifies presence of common API keys in environment variables
- **Dependencies**: Ensures required packages are available
- **Environment File**: Checks for .env file existence and content
- **Workspace Directory**: Verifies WORKSPACE_DIR environment variable

**Examples:**
```bash
# Basic setup check
swarms setup-check

# Verbose setup check with debug information
swarms setup-check --verbose
```

**Expected Output:**
```
🔍 Running Swarms Environment Setup Check

┌─────────────────────────────────────────────────────────────────────────────┐
│ Environment Check Results                                                  │
├─────────┬─────────────────────────┬─────────────────────────────────────────┤
│ Status  │ Check                   │ Details                                │
├─────────┼─────────────────────────┼─────────────────────────────────────────┤
│ ✓       │ Python Version          │ Python 3.11.5                          │
│ ✓       │ Swarms Version          │ Current version: 8.1.1                 │
│ ✓       │ API Keys                │ API keys found: OPENAI_API_KEY         │
│ ✓       │ Dependencies            │ All required dependencies available     │
│ ✓       │ Environment File        │ .env file exists with 1 API key(s)     │
│ ✓       │ Workspace Directory     │ WORKSPACE_DIR is set to: /path/to/ws   │
└─────────┴─────────────────────────┴─────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────────┐
│ Setup Check Complete                                                       │
├─────────────────────────────────────────────────────────────────────────────┤
│ 🎉 All checks passed! Your environment is ready for Swarms.               │
└─────────────────────────────────────────────────────────────────────────────┘
```

### `llm-council` Command

Run the LLM Council with multiple specialized agents that collaborate, evaluate, and synthesize responses.

The LLM Council follows a structured workflow:
1. **Independent Responses**: Each council member (GPT-5.1, Gemini 3 Pro, Claude Sonnet 4.5, Grok-4) independently responds to the query
2. **Peer Review**: All members review and rank each other's anonymized responses
3. **Synthesis**: A Chairman agent synthesizes all responses and rankings into a final comprehensive answer

```bash
swarms llm-council [options]
```

#### Required Arguments

| Argument | Type | Description |
|----------|------|-------------|
| `--task` | `str` | The query or question for the LLM Council to process |

#### Optional Arguments

| Argument | Type | Default | Description |
|----------|------|---------|-------------|
| `--verbose` | `bool` | `True` | Enable verbose output showing progress and intermediate results |

**Example:**
```bash
# Basic usage
swarms llm-council --task "What are the best energy ETFs right now?"

# With verbose output
swarms llm-council --task "What is the best approach to solve this problem?" --verbose
```

**How It Works:**

The LLM Council creates a collaborative environment where:
- **Default Council Members**: GPT-5.1 (analytical), Gemini 3 Pro (concise), Claude Sonnet 4.5 (balanced), Grok-4 (creative)
- **Anonymized Evaluation**: Responses are anonymized before evaluation to ensure honest ranking
- **Cross-Model Evaluation**: Each model evaluates all responses, often selecting other models' responses as superior
- **Final Synthesis**: The Chairman (GPT-5.1 by default) synthesizes the best elements from all responses

**Use Cases:**
- Complex problem-solving requiring multiple perspectives
- Research questions needing comprehensive analysis
- Decision-making scenarios requiring thorough evaluation
- Content generation with quality assurance

### `heavy-swarm` Command

Run HeavySwarm with specialized agents for complex task analysis and decomposition.

HeavySwarm follows a structured workflow:
1. **Task Decomposition**: Breaks down tasks into specialized questions
2. **Parallel Execution**: Executes specialized agents in parallel
3. **Result Synthesis**: Integrates and synthesizes results
4. **Comprehensive Reporting**: Generates detailed final reports
5. **Iterative Refinement**: Optional multi-loop execution for iterative improvement

```bash
swarms heavy-swarm [options]
```

#### Required Arguments

| Argument | Type | Description |
|----------|------|-------------|
| `--task` | `str` | The task for HeavySwarm to analyze and process |

#### Optional Arguments

| Argument | Type | Default | Description |
|----------|------|---------|-------------|
| `--loops-per-agent` | `int` | `1` | Number of execution loops each agent should perform |
| `--question-agent-model-name` | `str` | `"gpt-4o-mini"` | Model name for the question generation agent |
| `--worker-model-name` | `str` | `"gpt-4o-mini"` | Model name for specialized worker agents |
| `--random-loops-per-agent` | `bool` | `False` | Enable random number of loops per agent (1-10 range) |
| `--verbose` | `bool` | `False` | Enable verbose output showing detailed progress |

**Example:**
```bash
# Basic usage
swarms heavy-swarm --task "Analyze the current market trends for renewable energy"

# With custom configuration
swarms heavy-swarm \
  --task "Research the best investment strategies for 2024" \
  --loops-per-agent 3 \
  --question-agent-model-name "gpt-4" \
  --worker-model-name "gpt-4" \
  --random-loops-per-agent \
  --verbose
```

**Specialized Agent Roles:**

HeavySwarm includes specialized agents for different aspects of analysis:
- **Research Agent**: Fast, trustworthy, and reproducible research
- **Analysis Agent**: Statistical analysis and validated insights
- **Writing Agent**: Clear, structured documentation
- **Question Agent**: Task decomposition and question generation

**Use Cases:**
- Complex research tasks requiring multiple perspectives
- Market analysis and financial research
- Technical analysis and evaluation
- Comprehensive report generation
- Multi-faceted problem solving

## Error Handling

The CLI provides comprehensive error handling with formatted error messages:

### Error Types

| Error Type | Description | Resolution |
|------------|-------------|------------|
| `FileNotFoundError` | Configuration file not found | Check file path and permissions |
| `ValueError` | Invalid configuration format | Verify YAML/markdown syntax |
| `SwarmCLIError` | Custom CLI-specific errors | Check command arguments and API keys |
| `API Key Error` | Authentication issues | Verify API key configuration |
| `Context Length Error` | Model context exceeded | Reduce input size or use larger model |

### Error Display Format

Errors are displayed in formatted panels with:

- **Error Title**: Clear error identification

- **Error Message**: Detailed error description

- **Help Text**: Suggested resolution steps

- **Color Coding**: Red borders for errors, yellow for warnings


## Examples

### Basic Agent Creation

```bash
# Create a simple agent
swarms agent \
  --name "Code Reviewer" \
  --description "AI code review assistant" \
  --system-prompt "You are an expert code reviewer..." \
  --task "Review this Python code for best practices" \
  --model-name "gpt-4" \
  --temperature 0.1
```

### Loading Multiple Agents

```bash
# Load agents from markdown directory
swarms load-markdown \
  --markdown-path ./my_agents/ \
  --concurrent
```

### Running YAML Configuration

```bash
# Execute agents from YAML file
swarms run-agents \
  --yaml-file production_agents.yaml
```

### Autonomous Swarm Generation

```bash
# Generate swarm for complex task
swarms autoswarm \
  --task "Create a comprehensive market analysis report for tech stocks" \
  --model "gpt-4"
```

### LLM Council Collaboration

```bash
# Run LLM Council for collaborative problem solving
swarms llm-council \
  --task "What are the best strategies for reducing carbon emissions in manufacturing?" \
  --verbose
```

### HeavySwarm Complex Analysis

```bash
# Run HeavySwarm for comprehensive task analysis
swarms heavy-swarm \
  --task "Analyze the impact of AI on the job market in 2024" \
  --loops-per-agent 2 \
  --question-agent-model-name "gpt-4" \
  --worker-model-name "gpt-4" \
  --verbose
```

### Viewing All Features

```bash
# Display all available features
swarms features
```

## Configuration

### YAML Configuration Format

For `run-agents` command, use this YAML structure:

```yaml
agents:
  - name: "Research Agent"

    description: "Research and analysis specialist"
    model_name: "gpt-4"
    system_prompt: "You are a research specialist..."
    temperature: 0.1
    max_loops: 3
    
  - name: "Analysis Agent"

    description: "Data analysis expert"
    model_name: "gpt-4"
    system_prompt: "You are a data analyst..."
    temperature: 0.2
    max_loops: 5
```

### Markdown Configuration Format

For `load-markdown` command, use YAML frontmatter:

```markdown
---
name: Research Agent
description: AI research specialist
model_name: gpt-4
temperature: 0.1
max_loops: 3
---

You are an expert research agent specializing in...
```

## Advanced Features

### Progress Indicators

The CLI provides rich progress indicators for long-running operations:

- **Spinner Animations**: Visual feedback during execution


- **Progress Bars**: For operations with known completion states

- **Status Updates**: Real-time operation status


### Concurrent Processing

Multiple markdown files can be processed concurrently:

- **Parallel Execution**: Improves performance for large directories

- **Resource Management**: Automatic thread management

- **Error Isolation**: Individual file failures don't affect others


### Auto-upgrade System

```bash
swarms auto-upgrade
```

Automatically updates Swarms to the latest version with:

- Version checking

- Dependency resolution

- Safe update process


### Interactive Onboarding

```bash
swarms onboarding
```

Guided setup process including:

- API key configuration

- Environment setup

- Basic agent creation

- Usage examples

### Multi-Agent Collaboration

The CLI supports advanced multi-agent architectures:

#### LLM Council

Collaborative problem-solving with multiple specialized models:

```bash
swarms llm-council --task "Your question here"
```

**Features:**
- Multiple model perspectives (GPT-5.1, Gemini, Claude, Grok)
- Anonymous peer review and ranking
- Synthesized final responses
- Cross-model evaluation

#### HeavySwarm

Complex task analysis with specialized agent roles:

```bash
swarms heavy-swarm --task "Your complex task here"
```

**Features:**
- Task decomposition into specialized questions
- Parallel agent execution
- Result synthesis and integration
- Iterative refinement with multiple loops
- Specialized agent roles (Research, Analysis, Writing, Question)

### Feature Discovery

Quickly discover all available features:

```bash
swarms features
```

Displays comprehensive tables showing:
- All available commands
- Feature categories
- Command syntax
- Key parameters
- Usage examples


## Troubleshooting

### Common Issues

1. **API Key Not Set**

   ```bash
   export OPENAI_API_KEY="your-api-key-here"
   ```

2. **File Permissions**
   ```bash
   chmod 644 agents.yaml
   ```

3. **Model Not Available**
   - Verify model name spelling

   - Check API key permissions

   - Ensure sufficient quota


### Debug Mode

Enable verbose output for debugging:

```bash
swarms <command> --verbose
```

## Integration

### CI/CD Integration

The CLI can be integrated into CI/CD pipelines:

```yaml
# GitHub Actions example
- name: Run Swarms Agents

  run: |
    swarms run-agents --yaml-file ci_agents.yaml
```

### Scripting

Use in shell scripts:

```bash
#!/bin/bash
# Run multiple agent configurations
swarms run-agents --yaml-file agents1.yaml
swarms run-agents --yaml-file agents2.yaml
```

## Performance Considerations

| Consideration           | Recommendation                                      |
|------------------------|-----------------------------------------------------|
| Concurrent Processing  | Use `--concurrent` for multiple files               |
| Model Selection        | Choose appropriate models for task complexity        |
| Context Length         | Monitor and optimize input sizes                    |
| Rate Limiting          | Respect API provider limits                         |
| Multi-Agent Execution  | LLM Council and HeavySwarm execute agents in parallel for efficiency |
| Loop Configuration     | Adjust `--loops-per-agent` based on task complexity and time constraints |

## Security

### API Key Management

| Security Aspect         | Recommendation                                         |
|------------------------|--------------------------------------------------------|
| API Key Management     | Store keys in environment variables or `.env` file      |
| File Permissions       | Restrict access to configuration files                 |
| Input Validation       | CLI validates all inputs before execution              |
| Error Sanitization     | Sensitive information is not exposed in errors         |

### Bash Command Security Guardrails

When using autonomous agents with bash execution capabilities (`run_bash` tool), the CLI enforces security guardrails to prevent dangerous operations:

#### Blocked Command Patterns

The following command patterns are automatically blocked when agents attempt to execute them:

**Recursive/Forced Deletion:**
- `rm -rf`, `rm -fr`, `rm -r`

**Shell Injection:**
- `| sh`, `| bash`, `| zsh`
- `| python`, `| python3`, `| perl`, `| ruby`

**Disk Operations:**
- `dd if=`
- `mkfs`
- Raw disk writes to `/dev/sd*` or `/dev/nvme*`

**System Control:**
- `shutdown`, `reboot`, `halt`, `poweroff`

**Privilege Escalation:**
- `chmod 777 /`
- `chown` on `/etc` or `/bin`

**Malicious Patterns:**
- Fork bombs (`:(){`)

#### Additional Restrictions

- **Maximum command length**: 512 characters
- **Pattern matching**: Commands are checked against blocklist patterns (case-insensitive)
- **Error handling**: Blocked commands return an error message explaining why the command was rejected

#### Example Security Messages

```
Error: Command blocked: matches dangerous pattern ('rm', '-rf')
Error: Command exceeds maximum allowed length of 512 characters
```

#### Best Practices for Autonomous Agents

1. **Use `max_loops="auto"` carefully**: Autonomous agents with bash access should be monitored
2. **Restrict selected_tools**: Only enable `run_bash` when terminal access is truly needed
3. **Set WORKSPACE_DIR**: Limit agent file access to a specific directory
4. **Review agent actions**: Use `--verbose` to see what commands agents attempt to run
5. **Test in safe environments**: Always test autonomous agents in isolated environments first

```python
# Example: Safe agent configuration with restricted tools
agent = Agent(
    agent_name="Safe-Agent",
    model_name="gpt-4.1",
    max_loops="auto",
    selected_tools=[
        "create_plan",
        "think",
        "read_file",
        "list_directory",
        "create_file",
        "update_file",
        # "run_bash",  # Only enable if absolutely necessary
    ],
)
```

## Command Quick Reference

### Quick Start Commands

```bash
# Environment setup
swarms setup-check --verbose
swarms onboarding

# Get help
swarms --help
swarms help
```

### Interactive Chat

```bash
# Start interactive chat (default: claude-sonnet-4-5)
swarms chat

# Use different models
swarms chat --model-name claude-opus-4-6
swarms chat --model-name gpt-4o
swarms chat --model-name gemini/gemini-2.0-flash
```

### Agent Commands

```bash
# Create custom agent with task
swarms agent --name "Agent" --task "Task" --system-prompt "Prompt"

# Create agent in interactive mode (no task)
swarms agent --name "Agent" --system-prompt "Prompt"

# Use autonomous loops
swarms agent --name "Agent" --task "Task" --max-loops auto

# Run agents from YAML
swarms run-agents --yaml-file agents.yaml

# Load from markdown
swarms load-markdown --markdown-path ./agents/
```

### Multi-Agent Commands

```bash
# LLM Council
swarms llm-council --task "Your question"

# HeavySwarm
swarms heavy-swarm --task "Your complex task" --loops-per-agent 2 --verbose

# Auto-generate swarm
swarms autoswarm --task "Task description" --model "gpt-4"
```

## Support

For additional support:

| Support Option        | Link                                                                                  |
|----------------------|---------------------------------------------------------------------------------------|
| **Community**        | [Discord](https://discord.gg/EamjgSaEQf)                                              |
| **Issues**           | [GitHub Issues](https://github.com/kyegomez/swarms/issues)                            |
| **Strategy Sessions**| [Book a Call](https://cal.com/swarms/swarms-strategy-session)                         |
| **Documentation**    | [Full Documentation](https://docs.swarms.world)                                      |
