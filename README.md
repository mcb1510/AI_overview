# AI Overview

## What are LLMs?

Large language models (LLMs) are a type of deep learning model trained on immense amounts of data. They learn patterns in language that allow them to generate text and perform tasks such as answering questions, summarizing information, and writing content.

Training starts with a massive amount of data, billions or trillions of words from books, articles, websites, code, and other text sources. Data scientists oversee the cleaning and preparation of this data to reduce errors, duplication, and undesirable content. For example, the Chinchilla language model saw approximately **1.4 trillion words** during training. That is more than 10,000 words for every one word a 13-year-old has heard in their lifetime, according to the project [BabyLM](https://babylm.github.io/).

<p align="center">
<img src="https://babylm.github.io/images/model_sizes.png" alt="BabyLM comparison of language model training data and human language exposure" width="450">
</p>

The text is then broken down into smaller units called **tokens** through a process called *tokenization*. A token can be a word, part of a word, a character, or a punctuation mark. Breaking text into tokens helps the model work with language, including words it has rarely or never seen before. Meta reported that its Llama 3 language models were pretrained on more than **15 trillion tokens**. That’s 15,000,000,000,000 pieces of text used to help the models learn patterns in language. [Source: Meta](https://ai.meta.com/blog/meta-llama-3/)

Many LLMs use a design called the **transformer architecture**. It processes tokens in context to help predict what comes next. To help make these predictions, LLMs use a mechanism called **attention**. Attention helps the model consider which parts of the surrounding text are most relevant when processing a word or predicting what comes next. For example, in the sentence “The dog chased the ball because it was rolling,” attention helps the model connect “it” with “the ball.” This helps the model use context rather than looking at each word in isolation.


During pretraining, LLMs like GPT, Claude, and Gemini learn to **predict the next token** in a sequence. For example:

> “The sky is blue and the grass is ___.”

The model might predict “green.” It compares its prediction with the token that actually came next in the training text and adjusts itself to make better predictions. By repeating this process across a huge number of examples, the model learns patterns in language, including how words relate to one another and how context affects what comes next.


When an LLM generates a response, it uses those learned patterns to predict one token at a time. Each new token is based on the text that came before it. This process allows the model to produce useful responses, but it can also generate information that sounds correct even when it is wrong.

## Frontier Models

Frontier models are the most capable AI models available. They can answer complex questions, work with documents, and help write computer code. New models are released often, and no single model is best at everything. The main 3 US-based models are **ChatGPT** from OpenAI, **Claude** from Anthropic, and **Gemini** from Google.  There are also powerful models developed in China, such as **DeepSeek** and **Qwen**.

<p align="center">
<img src="https://www.grandlinux.com/assets/img/erp/messageImage_1771808796828.jpg" alt="frontier_models" width="450">
</p>

ChatGPT, Claude, and Gemini all offer free versions, as well as paid plans. Paid plans allow people to use more features and use the models more often (more token usage). Each service has its own plans and limits, which can change over time. You can check the current options for [ChatGPT](https://openai.com/chatgpt/pricing/), [Claude](https://claude.com/pricing), and [Gemini](https://support.google.com/gemini/answer/16275805?hl=en).


When you ask a model a question, it reads your question as **input tokens**. Its answer is made up of **output tokens**. The longer your question and the longer its answer, the more tokens are used. The model also receives earlier messages, instructions, and information from files you provide. Together, this information is called the **context**. The amount it can consider at one time is called the **context window**.

An AI model does not remember a conversation the way a person does. To use information from earlier in the conversation, that information must be made available to it again as context. For example, suppose you ask ChatGPT to summarize an article that uses 5,000 tokens. When you ask a follow-up question, the model receives the article and earlier conversation again, along with your new question. Even a short follow-up can therefore require thousands of input tokens. If you keep asking questions, the amount of context can grow with each response.

### Why token usage matters

The more questions you ask, documents you provide, and answers a model generates, the more tokens it processes. Long conversations can use even more because earlier information may be included again. How this affects you depends on how you access the model:

- **Free version:** You pay nothing, but your usage is limited. As you use the model, you get closer to that limit very quickly. Once you reach it, you may have to wait until the limit resets or switch to another model.
- **Paid subscription:** You pay a recurring fee and  get higher limits and more features. You will still reach a limit during a given period and have to wait when that limit is reached, even though you are paying.
- **API:** A program sends requests directly to the model. Instead of relying on a chat subscription, you typically pay separately for the tokens used. As you process more text and generate more answers, the cost will increase. For example, analyzing hundreds of documents will generally cost much more than analyzing one.

The main point is that more work uses more resources: with a free or subscription plan, you can reach your limit sooner; with an API, the bill can grow as usage increases.

## Open-Source Models

<p align="center">
<img src="https://media.licdn.com/dms/image/v2/D4D22AQHmIcNv-vVLsQ/feedshare-shrink_800/B4DZ259SerI0Ac-/0/1776941345106?e=2147483647&v=beta&t=4-5YY4zCrzteTyhwE6CZEMvGItoWPa2p7gJqf3V44y8" alt="oss_models" width="450">
</p>

Some LLMs are available for people to download and run on their own computers or servers. Examples include models from **Llama**, **Qwen**, **Nemotron**, **Kimi**, and **DeepSeek**. These are often called open-source models, though many are more accurately described as **open-weight models**. The weights, or parameters, are the values a model learns during training that determine how it uses language patterns to predict the next token. When available, they allow people to run and adapt the model, depending on its license.

When a model runs on a computer or server controlled by an organization, it is called a **local model**. Instead of sending every conversation to an outside AI provider, the organization can process them on its own infrastructure. This gives it more control over where information goes and how the model is used. Everything stays locally, and there is no outside model provider storing the data and charging for every token processed, and the organization can decide who can use it. There are still costs for the hardware and electricty.

Another benefit is that some models can be adapted for a particular field or task. For example, a model can be trained further on approved material to become more familiar with the subject and language used in that field. This is called **continued pretraining**, which we will explain later.

One challenge is that models small enough to run on ordinary computers may not perform as well as the most capable frontier models, especially on difficult tasks. However, smaller models can still be good enough for many uses, and some perform remarkably well for their size. Open-weight models also come in much larger sizes. With powerful computing equipment, an organization can run some of these larger models on its own infrastructure. Some are competitive with frontier models on certain tasks, although performance varies by model and should be tested for the intended use.

## Agents, Tools, Skills, MCP
As we explained earlier, an LLM generates a response by predicting the next token. This makes it useful as a chatbot: you can ask it questions, and it can write an answer. But generating text alone does not let it search the web, open a file, or carry out a task across several steps. To do those things, the model needs to be part of an **agent** with access to tools.

<p align="center">
<img src="https://empathy-technologies.com/wp-content/uploads/2025/05/what-is-agentic-ai-1024x549.webp" alt="agentinc_ai" width="450">
</p>

An **agent** uses an LLM in a loop to work on a task. The model considers what to do next, uses a tool when needed, receives the result, and then decides what to do next. This process can repeat until the task is complete or the agent needs help. The agent works within the instructions, tools, and permissions it has been given.

A **tool** is code that gives the agent a specific ability. For example, a web search tool lets it find information online, a calculator lets it perform calculations, and a file tool lets it read or create a document. The model can decide to use a tool, and the tool performs the action and returns the result.

A **skill** is a set of instructions in natural language for how to perform a particular kind of task. It can tell an agent what steps to follow, what to look for, and how to present the result. For example, a skill for reviewing documents might instruct the agent to identify the main findings and include the source for each one.

**MCP**, or **Model Context Protocol**, is a standard way to connect AI applications to tools and sources of information, whether they come from another provider or are built by the organization itself. It gives the application and the tool a common way to communicate. For example, an MCP connection to Brave Search can give an agent a web search tool.

**Example:** You ask an agent in ChatGPT to write and send an email. The agent uses the model to understand your request and draft the message. If it has a skill with instructions for writing emails, it can follow those instructions. It can then use a connected email tool, potentially through MCP, to prepare and send the message. The tool performs the action and returns the result to the agent. The agent can only access the account and perform actions it has permission to use; a person can review the draft before it is sent.

## Continued Pretraining and Fine-Tuning

A model learns general patterns from the data used during its initial training. But sometimes we want it to be more familiar with the domain of a particular field or better at a specific task. Two ways to adapt an existing model are **continued pretraining** and **fine-tuning**.

**Continued pretraining (CPT)** means continuing to train a model on more text from a particular area. For example, a model that has already learned general language patterns could be trained further on approved scientific articles and other relevant documents. During this training, it continues learning by predicting the next token, helping it become more familiar with the language and patterns in that material.

**Fine-tuning** means training an existing model further for a particular task or behavior, often using examples of the desired input and output. For example, a model could be given examples of long passages paired with short summaries to help it learn how to summarize in a particular format.

Both methods change the model through additional training. CPT focuses on further learning from a collection of text, while fine-tuning is often used to adapt behavior for a task. Neither guarantees that the model's answers will be correct, so the adapted model needs to be tested. The training material must also be appropriate and approved for use.

## GPUs and AI Hardware

A **GPU**, or **graphics processing unit**, is a computer component originally designed to process graphics. GPUs are also useful for AI because they can perform many calculations at the same time. Training an AI model and generating its responses require a large number of calculations, so GPUs can make these tasks much faster.

A GPU also has its own memory, often called **VRAM**. This memory holds information the GPU needs while working with a model. Larger models generally need more memory and computing power, so they may require multiple GPUs or more powerful equipment. The amount needed also depends on how the model is prepared and used.

One option is to use **local hardware**: GPUs in a computer or server owned or managed by an organization. This gives the organization control over the equipment and where the model runs. The organization is also responsible for the cost of the hardware, electricity, maintenance, and keeping the system available.

Another option is **cloud computing**. Providers such as **Amazon Web Services (AWS)** offer access to computers with GPUs over the internet. Instead of buying the equipment, an organization can rent computing resources to train or run a model. This can make it easier to use powerful hardware when needed, but the cost can grow with the type of GPU, how long it runs, and other resources used. Data handling and security also depend on how the cloud system is configured.

The choice depends on the model, how often the equipment will be used, the budget, and where the information needs to be processed. Both local and cloud hardware can be used to run open-weight models.

<p align="center">
<img src="https://media.overclock3d.net/2024/11/RTX-5090.jpg" alt="rtx5090" height="200">
<img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcS2Jcc8c-VGy7etJSi-IPDGKTG6aJJBh30nf5jACMMBkz_4vHCaa7ntDz3G&s=10" alt="dgx_spark" height="200">
<img src="https://esaitech.com/cdn/shop/articles/image_19_84df8947-6c96-4896-8391-97cd2662b308_900x.png?v=1787220526" alt="b300" height="200">


</p>

## Evaluating AI

How do we know if an AI model is actually good at a task? We **evaluate** it by giving it examples or questions and checking its answers. This helps us understand what the model does well, where it makes mistakes, and whether it is useful for the task we have in mind.

For example, if we want a model to classify emails as spam or not spam, we can test it on emails it has not seen during training and compare its predictions with the correct labels. We can then see how often it gets them right and what kinds of mistakes it makes. A model should also be tested with examples that represent the situations in which it will be used.

Evaluating an LLM can be more complicated because a question may have more than one acceptable answer. We might check whether its answers are correct, whether it follows instructions, or whether it can complete a task using tools. People can review the answers, and some parts of the evaluation can also be automated. The right test depends on what we want the model to do.

**Inspect AI** is a framework for evaluating LLMs. It helps people create a set of questions or tasks, give them to a model, and record and assess its responses. The same evaluation can be run on different models to compare how they perform. Inspect AI provides the tools for running the tests, but the people using it still need to choose good questions and decide how the answers should be judged. [Learn more about Inspect AI](https://inspect.aisi.org.uk/)

## Federated Learning

**Federated learning (FL)** is a decentralized approach to machine learning that allows multiple participants, called **clients**, to train an AI model together without sharing their raw data with one another.

Each client trains a copy of the model using its own local data. Instead of sending the data, each client sends the **model updates**, which are the changes made during training, to a server. The server combines the updates to improve the shared model, then sends the improved model back to the clients. This process can repeat over several rounds.


**NVIDIA FLARE** is an open-source framework that helps turn existing machine learning workflows into federated workflows. It provides tools for coordinating the clients, training models, and combining their updates. [Learn more about NVIDIA FLARE](https://developer.nvidia.com/flare)

For example, healthcare organizations could use NVIDIA FLARE to build a federated environment where they collaborate on a shared AI model while keeping patient data at their own locations. Such an environment can support:

- Patient data remaining at each participating organization.
- Authenticated and encrypted communication between participants.
- Research, model training, and inference, which means using a trained model to produce results.
- Multiple organizations collaborating on one model.
- Controls designed to support healthcare privacy and compliance requirements.

<p align="center">
<img src="federated_learning.png" alt="Federated learning with three clients and an NVIDIA FLARE server" height="350">
</p>

In this example, three clients collaborate through a federated learning server. Patient data stays at each client's location, while model updates are sent to the server and the updated shared model is sent back. An administrator can use the console to submit and monitor jobs.

## Machine Learning

**Machine learning** is a way to build models that learn patterns from data. Instead of writing a rule for every possible situation, we give an algorithm examples and let it learn relationships that can help with a task. The resulting model can then be used with new information.

For example, if we want to predict whether an email is spam, we can provide examples of emails that people have already labeled “spam” or “not spam.” The algorithm looks for patterns in those examples, such as words or other characteristics that are common in each category. After training, the model can use what it learned to classify a new email.

The information used to make a prediction is often called a **feature**. In the email example, features might describe the words in the message or whether it contains certain links. The answer we want to predict, such as “spam” or “not spam,” is called the **target** or **label**.

Models learn from the examples they receive, so the quality of the data matters. We test a model on data it did not see during training to find out how well it works on new examples. A model can make mistakes, and a pattern in data does not necessarily explain why something happens.

### Common machine learning tasks

- **Classification** predicts a category, such as whether an email is spam or not spam.
- **Regression** predicts a number, such as the number of visitors expected at a library next week.
- **Clustering** groups similar items without being given a correct category for each example. For example, it could group articles by similarities in their content.

Classification can also be used with images. For example, an image classifier can be trained on pictures labeled “cat” and “dog.” It learns visual patterns from those examples and predicts a label for a new picture. Image classifiers can also use more than two categories.

### Common models and when to use them

Different models learn patterns in different ways. The best choice depends on the task, the data, and how the result will be used.

| Model | What it does | When it may be useful |
| --- | --- | --- |
| **Linear regression** | Estimates a number from relationships between features and an outcome. | When predicting a number and starting with a relatively simple model, such as estimating the number of visitors. |
| **Logistic regression** | Estimates the probability of a category, often yes or no. | When classifying an outcome and looking for a relatively simple model whose relationships can be examined. |
| **Decision tree** | Makes predictions through a series of questions about the data. | When a clear set of decision rules would help people understand the model. |
| **Random forest** | Combines predictions from many decision trees. | When relationships may be more complex and a single tree is not accurate enough. |
| **Gradient-boosted trees** | Builds a series of trees that work together to improve predictions. | Often useful for structured data in rows and columns when predictive performance is important. |
| **Neural network** | Learns patterns through layers of connected calculations. | When working with complex data such as images, text, or audio, or when simpler models do not perform well enough. |
| **Image classification model** | A neural network trained to recognize visual patterns and assign images to categories. | When classifying images, such as identifying whether a picture contains a cat or a dog. A model already trained on many images can be adapted to a new task. |
| **K-means** | Groups similar examples into a chosen number of clusters. | When exploring possible groups in data without existing labels. |

These are starting points, not fixed rules. A more complex model is not always better. Comparing models on appropriate test data helps determine which one works best for the task.
