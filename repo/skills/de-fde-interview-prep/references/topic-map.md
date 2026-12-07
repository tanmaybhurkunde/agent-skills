# Topic map

Default roadmap of 8 modules plus a customer-discovery module. Use the learner's own module names if they have a roadmap. Scenario seeds are starting points: adapt the industry, tools and numbers to the learner's background, and never reuse a seed verbatim twice.

Contents: 1 ML fundamentals, 2 Model evaluation, 3 Data engineering for ML, 4 Classical ML pipelines, 5 LLM fundamentals, 6 Embeddings and RAG, 7 Agents and tool integration, 8 Production deployment and monitoring, 9 Customer discovery (FDE).

## 1. ML fundamentals

Skills: problem framing, baselines, leakage, splits, imbalance, bias-variance in practical terms.
- Beginner: You are asked to predict whether a customer will purchase a product. How do you approach it, from the business question to a first model?
- Intermediate: Your model's validation score is excellent but the team is suspicious. List the ways you would look for leakage in a customer-churn dataset.
- Advanced: Labels arrive 60 days after the event, and the business wants weekly retraining. How do you build a trustworthy training set and evaluation split?

DE expects: dataset construction, point-in-time correctness, data quality checks. FDE expects: framing the business metric, a simple baseline first, setting expectations.

## 2. Model evaluation

Skills: metric choice, thresholds, offline vs online gaps, drift, experiments.
- Beginner: Fraud is 0.2% of transactions and your model reports 99.8% accuracy. What do you tell the stakeholder?
- Intermediate: The model performs well in training and poorly in production. How do you investigate?
- Advanced: Design an evaluation plan for a ranking model where the cost of a false positive differs by customer segment, including how you would run the online test.

DE expects: logging for evaluation, label pipelines, drift detection on inputs. FDE expects: choosing metrics the customer cares about, explaining trade-offs plainly.

## 3. Data engineering for ML

Skills: feature pipelines, training-serving skew, freshness, late and out-of-order events, backfills, validation gates.
- Beginner: Describe the data flow for a feature such as "orders in the last 7 days" for both training and live scoring.
- Intermediate: A Kafka pipeline feeding an ML system shows delayed events. How do you handle data freshness and correctness?
- Advanced: A customer has millions of records across several databases and wants an AI recommendation system. Architect the data flow, including ingestion, identity resolution, feature storage and backfill.

DE expects: depth here (ingestion, schema evolution, idempotency, partitioning, quality checks, monitoring). FDE expects: knowing which source systems to ask about and what access and compliance questions come first.

## 4. Classical ML pipelines

Skills: reproducible pipelines, orchestration, retraining triggers, model registry, batch vs online scoring.
- Beginner: Turn a notebook that trains a model into a repeatable pipeline. What changes?
- Intermediate: Nightly batch scoring for 50 million rows is missing its deadline. How do you find the bottleneck and fix it?
- Advanced: Design retraining and rollout for a model that must never regress on a key segment, with rollback.

DE expects: orchestration, idempotent tasks, backfills, lineage. FDE expects: operating constraints in the customer's environment, handoff and documentation.

## 5. LLM fundamentals

Skills: choosing a model and API, context limits, structured output, prompting vs fine-tuning, cost and latency, rate limits, caching, hallucination handling.
- Beginner: A support team wants ticket summaries. How do you choose a model and decide the prompt design?
- Intermediate: Your LLM feature's monthly bill is three times the estimate. How do you find out why and reduce it without hurting quality?
- Advanced: An extraction job must return valid JSON for 99.9% of documents. How do you design for that, including failure handling and evaluation?

DE expects: batch LLM jobs, retries, backpressure, cost accounting. FDE expects: model selection with justification, prompt and output contracts, explaining limits to a customer.

## 6. Embeddings and RAG

Skills: chunking, embedding choice, hybrid search, reranking, metadata filters, index freshness, permissions, retrieval and answer evaluation.
- Beginner: Walk through how a RAG system answers a question from company documents, and where it can go wrong.
- Intermediate: Your RAG application returns irrelevant answers although the correct documents are indexed. How do you troubleshoot it, in what order?
- Advanced: Design RAG over a customer's wiki, tickets and PDFs where users may only see documents they are permitted to read, and content changes hourly.

DE expects: ingestion pipelines, parsing quality, incremental indexing, deduplication, vector store scaling. FDE expects: retrieval vs generation failure separation, an evaluation set, permission handling, setting accuracy expectations.

## 7. Agents and tool integration

Skills: tool design, tool selection failures, loops, guardrails, idempotency, human-in-the-loop, tracing, evaluation.
- Beginner: Explain how an agent decides to call a tool, and what a good tool description contains.
- Intermediate: An AI agent repeatedly calls the wrong tool. How do you debug and improve it?
- Advanced: An agent can issue refunds. Design the safeguards, observability and evaluation before it goes live.

DE expects: reliable data access for tools, idempotent side effects, audit logs. FDE expects: scoping what the agent may do, failure behavior the customer can accept, trace-driven debugging.

## 8. Production deployment and monitoring

Skills: latency budgets, cost control, fallbacks, observability, drift, canary and rollback, PII, SLAs.
- Beginner: What would you monitor for a deployed RAG chatbot in its first week?
- Intermediate: Response time doubled after a data growth spike. How do you diagnose it?
- Advanced: The primary model provider has a 40-minute outage during a customer's peak. What should the design have done, and what do you do now?

DE expects: pipeline and data-quality monitoring, alerting, backfill procedures. FDE expects: incident communication, service levels, cost and reliability trade-offs agreed with the customer.

## 9. Customer discovery (FDE, cross-cutting)

Use alongside any module, especially for FDE candidates.
- A customer says "we want an AI assistant for our operations team." What do you ask in the first meeting, and what do you build first?
- The proof of concept impressed the executives but the pilot users stopped using it after two weeks. How do you find out why?
- The customer's data is messy, their security team is cautious, and they want results in a month. How do you scope and sequence the work?

Expect: clarifying questions, success metric, smallest valuable slice, risks and dependencies, stakeholder communication.
