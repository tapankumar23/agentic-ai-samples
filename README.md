# Agentic AI Samples

Sample Jupyter notebooks demonstrating agentic AI workflows with `LangGraph`, `LangChain`, and provider-flexible chat model setup.

## Contents

- `00_test_installation.ipynb`: basic environment and package verification
- `01_bmi_workflow.ipynb`: simple workflow example using BMI classification
- `02_simple_llm_workflow.ipynb`: minimal LLM workflow
- `03_prompt_chaining.ipynb`: prompt chaining example
- `04_batsman_workflow.ipynb`: cricket-themed workflow example
- `05_UPSC_essay_workflow.ipynb`: essay evaluation workflow with structured scoring
- `06_quadratic_equation_workflow.ipynb`: math workflow example
- `07_review_reply_workflow.ipynb`: customer review sentiment and response workflow
- `08_X_post_generator.ipynb`: social post generation workflow
- `model_factory.py`: shared chat model factory for multiple providers

## Requirements

- Python 3.11+
- Jupyter Notebook or JupyterLab
- API key for at least one supported provider

## Setup

Create and activate a virtual environment:

```bash
python -m venv myenv
source myenv/bin/activate
```

Install dependencies:

```bash
pip install langgraph langchain langchain_openai python-dotenv jupyter
```

## Environment Variables

Create a `.env` file in the project root and add one or more of the following keys:

```env
OPENROUTER_API_KEY=your_openrouter_key
GLM_API_KEY=your_glm_key
GEMINI_API_KEY=your_gemini_key
```

## Shared Model Factory

The project uses `model_factory.py` to keep model setup reusable across notebooks.

Default provider:

- `get_chat_model()` uses OpenRouter by default

Supported providers:

- `openrouter`
- `glm`
- `gemini`

Example:

```python
from model_factory import get_chat_model, get_glm_model, get_gemini_model

model = get_chat_model()
glm_model = get_glm_model()
gemini_model = get_gemini_model()
```

You can also select a provider explicitly:

```python
from model_factory import get_chat_model

model = get_chat_model("openrouter")
```

## Running The Notebooks

Start Jupyter:

```bash
jupyter notebook
```

Then open any notebook and run it from top to bottom.

If a notebook was edited while the kernel was already running, restart the kernel before rerunning cells so the latest saved definitions are loaded.

## Notes

- `.env` is ignored by git and should not be committed
- `myenv/` is ignored by git
- Some provider/model combinations may return less reliable structured output on free tiers
- For structured workflows, rerunning from a clean kernel gives the most predictable results



## Persistance Benefits
# Short Term Memory
# Fault Tolerance
# Human In the Loop
# Time Travel

Thread_ID
Checkpoint Id 
workflow get State
workflow get State History
workflow update state 


