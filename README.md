# AI, explained for the Boise State community

A practical introduction for students, faculty, staff, and researchers. No technical background required.

Artificial intelligence can help people work with information, recognize patterns, and explore possible outcomes. This guide explains the main ideas in everyday language, shows where they might be useful on campus, and points out questions to ask before relying on a result. The examples are **illustrations**, not claims about tools Boise State currently uses.

## Start here

- [What is AI?](#what-is-ai)
- [Large language models (LLMs)](#large-language-models-llms)
- [Open-source and open-weight LLMs](#open-source-and-open-weight-llms)
- [AI agents](#ai-agents)
- [Fine-tuning](#fine-tuning)
- [Machine learning and classification](#machine-learning-and-classification)
- [Prediction](#prediction)
- [Federated learning](#federated-learning)
- [Using AI responsibly](#using-ai-responsibly)
- [Glossary and further reading](#glossary-and-further-reading)

## What is AI?

**Artificial intelligence (AI)** is a broad term for computer systems that perform tasks associated with human intelligence, such as recognizing patterns, working with language, and making predictions. Different kinds of AI solve different problems: a tool that sorts emails is not necessarily a chatbot.

**Machine learning** is one approach to AI. Instead of writing a separate rule for every situation, people use examples to train a *model* to recognize patterns. A model's output is an estimate based on those patterns, so its usefulness depends on the data, the task, and how well it is tested.

Think of the relationship as: **AI → machine learning → some language models**. Not all AI is machine learning, and not all machine learning generates text.

## Large language models (LLMs)

A **large language model** is trained on large amounts of text and other data to identify patterns in language. Given a prompt, it generates a response by predicting pieces of text in context. A chatbot is an interface that may use an LLM; the chatbot and the model are not the same thing.

**Campus example:** A staff member asks an approved assistant to turn a public event announcement into a shorter, more welcoming version. The staff member checks the dates, accessibility information, and tone before sharing it.

LLMs can help draft, summarize, brainstorm, translate, and explain. They can also produce convincing mistakes, invent citations, reflect biases, or miss context. A fluent answer is not proof that an answer is correct. Ask for sources and check the original material. Do not enter student records, research data, or other sensitive information into a tool unless its use is authorized for that data.

**Try it:** “Explain machine learning to a first-year student using a library example. Then give me three questions I should ask about its limitations.”

## Open-source and open-weight LLMs

Some model developers make a model's **weights**—the numerical values learned during training—available for others to download and run. These are often called *open-weight* models. Some projects also release code and other materials, but availability and license terms vary; downloadable weights alone do not necessarily mean a model is fully open source.

**Campus example:** A research group could evaluate an available model on an approved university-managed computer to explore a specialized research task. Running it locally can offer more control over the environment, but it does not automatically make the system private or secure.

Before choosing one, check its license, computing requirements, updates, evaluation results, and how data is handled. Compare those tradeoffs with a hosted service, where a provider runs the model and access is usually through an app or API.

## AI agents

An **AI agent** is a system that uses a model together with instructions and tools to work toward a goal, often over multiple steps. An agent might decide what information it needs, search approved sources, and draft a result. The tools and permissions given to it determine what actions it can take.

**Campus example:** An agent could look through a set of public departmental pages and draft a comparison of event information. A person should review the sources and the draft before it is shared. If an agent can send messages or change records, those actions need appropriate permissions and oversight.

An agent can misunderstand the goal, use outdated information, or make errors across several steps. Define its boundaries, keep people involved in consequential decisions, and test its work.

## Fine-tuning

**Fine-tuning** means continuing to train an existing model on additional examples so its behavior is better suited to a particular task. For instance, examples of questions and preferred answers might help a model follow a consistent response format.

**Campus example:** A team could evaluate whether fine-tuning a model on approved, representative examples improves how it classifies research abstracts. They would set aside separate examples for testing and compare the result with a simpler baseline.

Fine-tuning changes the model; it is different from simply writing a better prompt or giving the model relevant documents to consult. It is not a guaranteed way to add current facts or eliminate errors. It also requires suitable data, permission to use it, and ongoing evaluation.

## Machine learning and classification

A **classification algorithm** learns to assign an item to a category based on examples. For example, an email filter might classify a message as “spam” or “not spam.”

**Campus example:** A team could train a classifier to sort anonymous feedback into topics such as dining, transportation, and facilities, helping staff see recurring themes. People would still check a sample because comments can fit multiple categories or be misunderstood.

A classifier can make **false positives** (assigning a category when it does not apply) and **false negatives** (missing a category that does apply). Evaluate both kinds of error, especially when mistakes affect people differently. A historical pattern can reflect past inequities rather than a fair decision rule.

## Prediction

A prediction estimates an unknown or future outcome from available information. It may be a number, a probability, or a category. For example, a model could estimate next week's demand for a campus service using historical usage and calendar information.

Predictions are not certainties and do not necessarily explain *why* something happens. Check how accurate a model is on data it has not seen, how its performance varies across groups and circumstances, and whether the conditions have changed since it was trained. A prediction about a person should not substitute for their voice or a human decision process.

## Federated learning

**Federated learning** is a way to train a shared model across multiple participating organizations or devices. Each participant trains using data held locally and shares model updates for a coordinating system to combine. The process can repeat over several rounds.

**Research example:** Several institutions might collaborate on a model while keeping their original research datasets at their respective sites. This can reduce the need to move raw records, but the updates can still reveal information in some circumstances. Privacy protections, agreements, security, and evaluation are still needed.

## Using AI responsibly

Before using an AI tool for a university task, ask:

1. **Is it appropriate?** Does the task benefit from AI, and who could be affected by an error?
2. **Is the data allowed?** Follow current Boise State policies, course rules, research agreements, and data-handling requirements. Use approved tools for the data involved.
3. **Can I verify the result?** Check facts, calculations, citations, and the original sources. Test outputs with representative examples.
4. **Is it fair and accessible?** Consider who might be excluded or harmed and whether the result works for people with different needs.
5. **Who is accountable?** Keep a person responsible for decisions, disclose AI use when required, and provide a way to correct mistakes.

For high-impact decisions involving people, seek appropriate institutional guidance and human review.

## Glossary and further reading

- **Algorithm:** A procedure a computer follows to perform a task.
- **Model:** A system that has learned patterns from data and uses them to produce an output.
- **Training data:** Examples used to teach a model patterns.
- **Prompt:** The instructions or information given to a generative AI system.
- **Inference:** Using a trained model to produce an output for a new input.
- **Hallucination:** An AI-generated statement that is incorrect or unsupported, sometimes presented confidently.

Explore further:

- [Elements of AI](https://www.elementsofai.com/) — a beginner-oriented introduction.
- [Google Machine Learning Crash Course](https://developers.google.com/machine-learning/crash-course) — approachable lessons and exercises.
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) — guidance on managing AI risks.
- [Hugging Face: Large Language Models](https://huggingface.co/learn/llm-course/) — a more technical next step for language models.

---

Have a suggestion or spotted an error? [Open an issue](https://github.com/mcb1510/AI_overview/issues) to help improve this guide.
