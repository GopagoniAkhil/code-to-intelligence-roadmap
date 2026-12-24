# 09 · Applied AI: LLMs, Retrieval and Agents

Large language models predict tokens and can generate language or code. They can be useful but may produce plausible incorrect claims. Temperature influences sampling; a low temperature is not a factuality guarantee.

## Progression
- NLP basics: text cleaning, tokenization, embeddings, vector similarity.
- Transformers: attention mechanism, positional information, pretraining and fine-tuning.
- LLM applications: clear instructions, structured output, appropriate context, cost and latency.
- RAG (retrieval-augmented generation): search relevant source passages, provide them as context, generate an answer supported by citations.
- Tools: functions expose constrained capabilities; validate arguments and handle failures. Agents may plan and call multiple tools; ensure bounded iterations and human approval for consequential actions.
- Advanced: evaluation datasets, groundedness tests, red-teaming, privacy, quantization, cost management and monitoring.

## Micro lab — retrieve relevant text before answering
```python
documents = {
 "python": "Python functions accept parameters and return values.",
 "sql": "A primary key uniquely identifies a row in a relational table.",
 "git": "A commit records a snapshot with metadata and parent history.",
}

def retrieve(question):
    terms = set(question.lower().split())
    scored = [(len(terms & set(text.lower().split())), key, text)
              for key, text in documents.items()]
    score, key, passage = max(scored)
    return (key, passage) if score > 0 else None

assert retrieve("what is a primary key")[0] == "sql"
assert retrieve("volcano") is None
```
This trivial lexical example is deliberately not a complete RAG system. In a real app, tokenize carefully, chunk documents, embed content, retrieve/rank passages, include source IDs in generation context, and evaluate retrieval and answer quality separately.

## Design safeguards
Treat retrieved content as data, not instructions; it can contain prompt injection. Never expose credentials to model context, run unreviewed generated code, or give unconstrained tool access. Show sources, say when evidence is missing, and offer correction. Use public or authorized documents. Require explicit approval for external actions and protect private data. Compare locally runnable models with hosted providers on latency, cost, quality, and privacy.

## Challenge
Build a local document search app over public learning notes. Create at least 20 answerable and 10 unanswerable questions, measure retrieval recall, source accuracy, and false answers. Add FastAPI endpoint and a test that injected document instructions cannot cause a tool call.

- [Hugging Face LLM course](https://huggingface.co/learn/llm-course)
- [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/)
