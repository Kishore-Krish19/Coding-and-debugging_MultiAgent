# Multi-Agent AI Coding Assistant

A simple **multi-agent coding assistant built manually in Python** using a locally running Hugging Face language model. The project contains two role-based agents that share the same model:

- **Code Writer Agent** — generates Python code from a natural-language request and attempts revisions.
- **Debugger Agent** — inspects generated or supplied code, reports potential issues, and suggests fixes.

The agents communicate through Python function calls, without using an agent orchestration framework such as CrewAI, AutoGen, or LangGraph.

## Features

- Generate Python code from text instructions.
- Ask the Debugger Agent to inspect existing code or Writer output.
- Route user requests to writing or debugging actions using simple keyword checks.
- Send debugging feedback to the Writer Agent for **one correction attempt**.
- Run a second debugging inspection after a correction in the writing workflow.
- Run the model locally, without paid inference API requests.

## Technology stack

- **Python**
- **PyTorch** (`torch`)
- **Hugging Face Transformers** (`transformers`)
- **Accelerate** (`accelerate`, for model device placement)
- **Model:** [`Qwen/Qwen2.5-Coder-1.5B-Instruct`](https://huggingface.co/Qwen/Qwen2.5-Coder-1.5B-Instruct)

## Project structure

```text
MultiAgent/
├── basic_agent.py     # Model loading, routing, agents, and feedback logic
├── README.md
└── .venv/             # Local virtual environment (not committed)
```

## Setup

### 1. Create and activate a virtual environment

Run these commands from the project folder in **Windows PowerShell**:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

### 2. Install dependencies

```powershell
python -m pip install --upgrade torch transformers accelerate
```

### 3. Confirm the model configuration

The script loads the following model:

```python
MODEL = "Qwen/Qwen2.5-Coder-1.5B-Instruct"

tokenizer = AutoTokenizer.from_pretrained(MODEL)
model = AutoModelForCausalLM.from_pretrained(
    MODEL,
    dtype=torch.float32,
    device_map="cpu"
)
```

Make sure `basic_agent.py` imports `torch`, `AutoTokenizer`, and `AutoModelForCausalLM`. The model downloads automatically on first use and is cached for subsequent runs. CPU execution is supported but may be slow. No Hugging Face API token is needed to download and run this public model locally.

## Run the application

```powershell
python basic_agent.py
```

Enter a request such as:

```text
write a Python function to check whether a number is prime
```

Or request debugging directly:

```text
debug this Python code: def add(a, b): return a - b
```

For direct debugging, include the code in the text prompt; the current prototype does **not** read source files automatically.

## How it works

### Writing workflow

```text
User request
    |
    v
Keyword-based task router
    |
    v
Code Writer Agent
    |  generates code
    v
Debugger Agent
    |  inspects Writer output
    v
needs_correction(debugger_output)
    |                     |
    | No issues reported  | Issues reported
    v                     v
Keep original code    Writer receives code + debugging feedback
                          |
                          v
                     Revised code
                          |
                          v
                     Debugger rechecks
                          |
                          v
                     Show final report
```

The writing workflow makes at most **one** correction attempt. A final debugging report is not proof that the code executes successfully.

### Direct debugging workflow

When the request is routed to `debug`, the Debugger analyzes the provided text. If the report indicates a problem, the Writer is asked to generate corrected code. In this branch, the current prototype does not automatically perform a second debugging pass.

## Main functions

| Function | Purpose |
| --- | --- |
| `decide_action(task)` | Uses keywords to select `write`, `debug`, or an unrecognized action. |
| `write_code(task)` | Sends a code-writing prompt to the shared language model and returns its response. |
| `debug_code(task)` | Sends a debugging prompt to the same model and returns its analysis. |
| `needs_correction(debugger_output)` | Checks the debugging response for known no-bug messages to decide whether to request a revision. |

### Agent implementation

Each agent uses a distinct **system prompt** but shares the same loaded model. Generation follows these steps:

1. Create `system` and `user` messages.
2. Format and tokenize them using `tokenizer.apply_chat_template(...)`.
3. Generate output using `model.generate(...)`.
4. Remove input tokens from the generated sequence.
5. Decode the generated tokens to text.
6. Return the response to the calling function or agent.

## Important limitations

This is a **learning prototype**, not a production code execution or verification system.

- **No code execution:** Debugging is based on language-model inspection, not running the program or tests.
- **No guarantee of correctness:** The model can miss real defects or invent problems.
- **Simple routing:** Keyword rules can misinterpret requests containing multiple actions.
- **Fragile status detection:** `needs_correction()` relies on exact text matches (for example, `NO_BUGS_FOUND` or `The code has no bugs.`). Other correct responses may be classified as needing changes.
- **Mixed output:** The Writer may return Markdown explanations as well as code.
- **Limited output length:** A low `max_new_tokens` value can truncate answers.
- **No sandbox:** Do not execute generated or untrusted code without appropriate isolation and review.
- **No model fine-tuning:** The project uses role prompts and feedback; it does not retrain model weights.

## Possible future enhancements

- Require structured debugging responses, such as JSON with `status`, `issues`, and `corrected_code` fields.
- Extract Python code blocks before passing them between agents.
- Read and write local `.py` files with explicit path restrictions.
- Add syntax checks and automated tests in an isolated environment.
- Add test-result feedback and a configurable retry limit.
- Separate the coordinator, agents, and model-loading code into modules.

## Project objective

Demonstrate the fundamentals of a manually implemented multi-agent AI workflow: **task routing, role-specific prompts, shared model inference, agent-to-agent communication, and a bounded feedback loop**.
