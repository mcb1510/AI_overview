# AI Overview

## What are LLMs?

Large language models (LLMs) are a type of deep learning model trained on immense amounts of data. They learn patterns in language that allow them to generate text and perform tasks such as answering questions, summarizing information, and writing content.

Training starts with a massive amount of data—billions or trillions of words from books, articles, websites, code, and other text sources. Data scientists oversee the cleaning and preparation of this data to reduce errors, duplication, and undesirable content.

The text is then broken down into smaller units called **tokens** through a process called *tokenization*. A token can be a word, part of a word, a character, or a punctuation mark. Breaking text into tokens helps the model work with language, including words it has rarely or never seen before.

**How much data is that?** Meta reported that its Llama 3 language models were pretrained on more than **15 trillion tokens**. That’s 15,000,000,000,000 pieces of text used to help the models learn patterns in language. [Source: Meta](https://ai.meta.com/blog/meta-llama-3/)

**Putting the scale in perspective:** The BabyLM project reports that the Chinchilla language model saw approximately **1.4 trillion words** during training. That is more than 10,000 words for every one word a 13-year-old has heard in their lifetime, according to the project. [Source: BabyLM](https://babylm.github.io/)

<img src="https://babylm.github.io/images/model_sizes.png" alt="BabyLM comparison of language model training data and human language exposure" width="450">

The Llama example counts **tokens**, while the Chinchilla comparison counts **words**. These are related, but they are not the same measurement.

During training, the model’s central task is to **predict the next token** in a sequence. For example:

> “The sky is blue and the grass is ___.”

The model might predict “green.” It compares its prediction with the token that actually came next in the training text and adjusts itself to make better predictions. By repeating this process across a huge number of examples, the model learns patterns in language—including how words relate to one another and how context affects what comes next.

To help make these predictions, LLMs use a mechanism called **attention**. Attention helps the model consider which parts of the surrounding text are most relevant when processing a word or predicting what comes next.

For example, in the sentence “The dog chased the ball because it was rolling,” attention helps the model connect “it” with “the ball.” This helps the model use context rather than looking at each word in isolation.

When an LLM generates a response, it uses those learned patterns to predict one token at a time. Each new token is based on the text that came before it. This process allows the model to produce useful responses, but it can also generate information that sounds correct even when it is wrong.
