# Exploring models

Research notes for the Model Explorer (docs/models.html).

## Three mini-models, one question

1. Rule-based: keyword to canned answer. Fast, brittle.
2. Retrieval: match the question against the project's own archive and quote it. Grounded, limited to what the archive contains.
3. Chain-of-thought: show the steps before the answer. Most useful, and the steps themselves must be checked.

Real language models combine these ideas at scale: retrieval over a huge corpus, learned patterns instead of hand-written rules, and step-by-step generation that can drift.

## How to evaluate a model

Accuracy, reasoning trace, hallucination, grounding in your own archive, cost and privacy, and failure mode (what it does when it does not know). Test every model on a question you already know the answer to first.
