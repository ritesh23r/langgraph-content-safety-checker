# LangGraph Content Safety Checker

A LangGraph workflow that scores text for toxicity, copyright risk and cultural sensitivity using parallel LLM nodes and a custom state reducer.

## How it works

```mermaid
graph TD
    START --> toxicity_node
    START --> copyright_node
    START --> culture_node
    toxicity_node --> END
    copyright_node --> END
    culture_node --> END
```

All three nodes run in parallel and write to the same state key, `safety_scores`. The reducer `merge_score_dicts` combines their results into one dictionary.

| Score | What it checks |
|---|---|
| `toxicity_score` | Profanity, aggression, hate speech |
| `copyright_risk` | Plagiarism, unoriginality, trademark risk |
| `cultural_insensitivity` | Regional, political and cultural sensitivities |

Each score runs from 0 (safe) to 100 (high risk).

## Tech stack

Python, LangGraph, LangChain, Groq and Qwen

## Setup

```bash
git clone https://github.com/<your-username>/langgraph-content-safety-checker.git
cd langgraph-content-safety-checker

python -m venv .venv
.venv\Scripts\activate        # Windows
# source .venv/bin/activate   # macOS / Linux

pip install langgraph langchain-groq python-dotenv
```

Create a `.env` file in the project folder:

```text
GROQ_API_KEY=your_api_key_here
```

## Usage

```bash
python parallel_reducers.py
```

To check your own text, edit `sample_script` in `parallel_reducers.py`.

Example output:

```text
{'copyright_risk': 100, 'cultural_insensitivity': 85, 'toxicity_score': 65}
```

Scores can vary between runs and models.

## Limitations

- If the model's reply isn't a plain integer, the score defaults to `0`, so a failed check looks safe.
- The scores are an LLM's judgment. The copyright check does not compare text against any source, so it is not a plagiarism detector or legal advice.

## Roadmap

- Add scoring rubrics for more consistent results
- Report failed checks separately from safe scores
