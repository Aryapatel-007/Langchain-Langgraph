# LangChain & LangGraph, by example

Nine small notebooks that build up the core LangGraph patterns one at a time, from a graph
with no LLM at all to a chatbot with memory. Every notebook runs locally on
[Ollama](https://ollama.com) (`llama3.1`), so no API keys are needed.

| # | Notebook | Pattern it teaches |
| --- | --- | --- |
| 0 | [`0_test_installation`](0_test_installation.ipynb) | Checking the install, the smallest `StateGraph` |
| 1 | [`1_bmi_claculator`](1_bmi_claculator.ipynb) | **Sequential** graph with typed state, no LLM |
| 2 | [`2_simple_workflow`](2_simple_workflow.ipynb) | A single LLM node: question in, answer out |
| 3 | [`3_batsman`](3_batsman.ipynb) | **Parallel fan-out / fan-in:** compute stats side by side, then summarise |
| 4 | [`4_UPSC_score_analysis`](4_UPSC_score_analysis.ipynb) | Parallel **LLM evaluators** with structured (Pydantic) output, merged with a reducer |
| 5 | [`5_review_diagnosis`](5_review_diagnosis.ipynb) | **Conditional routing:** sentiment decides which branch runs |
| 6 | [`6_X_content_creation_review`](6_X_content_creation_review.ipynb) | **Generator–evaluator–optimizer loop:** draft a post, critique it, revise until approved |
| 7 | [`7_chatbot`](7_chatbot.ipynb) | Chatbot with message state and `add_messages` |
| 8 | [`8_joke_with_persistance`](8_joke_with_persistance.ipynb) | **Persistence:** checkpointing with `InMemorySaver`, resuming a thread |

## Setup

```bash
ollama pull llama3.1
pip install langgraph langchain-ollama langchain-core pydantic python-dotenv jupyter
jupyter notebook
```

Most notebooks render their graph with `IPython.display`, so you can see the structure
before running it.
