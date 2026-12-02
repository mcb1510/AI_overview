# AI for rural health: a guide for health science collaborators

A plain-language introduction to the AI concepts behind a proposed rural health research project. This guide is for clinicians, researchers, and health science partners; no computing background is required.

## The question we want to explore

Rural hospitals may have limited resources and limited access to AI expertise. One possible research goal is to understand **which factors are associated with emergency department visits** and whether we can use available information to predict future visits accurately enough to support planning or care.

This is a proposed research direction, not a description of a validated clinical tool. The team will need to define the population, outcome, prediction time frame, data sources, and intended use with clinical and community partners. An association does not prove a factor causes an emergency visit, and a prediction does not explain why an individual will visit.

## The big picture

```text
A research question shaped with health science partners
                         ↓
Data review + literature + clinical knowledge
                         ↓
Candidate factors and a clearly defined outcome
                         ↓
Traditional machine learning models make predictions
                         ↓
Test accuracy, fairness, and usefulness with clinical partners
                         ↓
Explore federated learning across participating hospitals
```

Language models and agents may help the team explore information and document its work. Statistical analysis and predictive models then need to test the proposed factors against appropriate data. Federated learning is a possible way for hospitals to collaborate on model training without routinely pooling their raw records. **Every stage requires human oversight, privacy protections, and evaluation.**

## 1. What is artificial intelligence?

**Artificial intelligence (AI)** is a broad name for computer systems that perform tasks such as recognizing patterns, working with language, or making predictions. AI is not one single tool.

**Machine learning (ML)** is a way of building some AI systems: a computer learns patterns from examples instead of being given a rule for every situation. A *model* is the resulting system that uses those patterns to produce an output.

A language model that summarizes a paper and a prediction model that estimates the likelihood of an emergency visit are both examples of AI, but they do different jobs and must be evaluated differently.

## 2. Large language models and frontier models

A **large language model (LLM)** is trained on large amounts of data to recognize patterns in language and generate responses. It can help summarize documents, explain concepts, draft text, and assist with code. It does not automatically know whether a statement is true and can produce confident errors or invented citations.

A **frontier model** generally means a highly capable model near the leading edge of what is available. A hosted frontier model may be useful for complex research tasks, subject to funding, evaluation, contracts, and the data permissions for that service. Greater capability does not guarantee accuracy, clinical suitability, or privacy.

**Possible role in this project:** Help a researcher summarize approved literature and suggest questions about factors that might be associated with emergency visits. A health science researcher checks the original papers, evaluates the suggestions, and decides which are worth studying. Suggestions are hypotheses—not established predictors or causes.

## 3. Open-weight and local language models

Some models have publicly available **weights**, the numerical values learned during training. These are often called *open-weight models*. Licenses and access to training data and code differ, so open-weight does not always mean fully open source.

A **local model** runs on computing infrastructure controlled by the organization rather than requiring every request to be sent to an external model provider. Local deployment can give a team more control over data handling and customization. It still needs access controls, security, suitable hardware, maintenance, and testing. Running locally alone does not guarantee privacy or clinical readiness.

A model may be used to help work with approved domain materials, for example, but its access to health information depends on the project's approvals and safeguards.

## 4. Continued pretraining and fine-tuning

**Continued pretraining (CPT)** takes an existing language model and trains it further on a collection of domain-specific material. For example, a team might continue training a local model on appropriately authorized health-domain text so it becomes more familiar with that language. Data quality, permission to use the material, computing costs, and evaluation all matter.

**Fine-tuning** is additional training intended to adapt a model to a particular task or behavior, often using examples of desired inputs and outputs. For instance, a model might be fine-tuned to follow a particular document classification format.

These approaches change the model. They differ from giving a model instructions in a **prompt** or providing relevant documents for it to consult when answering. Neither continued pretraining nor fine-tuning guarantees factual accuracy, protects sensitive data by itself, or replaces clinical validation.

## 5. Agents: AI systems that use tools

An **AI agent** combines a model with instructions and tools to work toward a goal, potentially across several steps. Depending on its permissions, it might search approved documents, inspect a dataset's documentation, write code, or prepare a report.

**Possible role:** An agent could help assemble a list of candidate factors from approved literature and available data descriptions, then prepare a report for a researcher to review. A separate check might flag missing values, inconsistent units, or other data-quality issues. These checks must be designed and verified by the team; an agent can miss problems or introduce new ones.

The team should limit what an agent can access and do, document its actions, and require people to review outputs and consequential actions. An agent's suggestions do not replace clinical expertise, statistical analysis, or institutional approval.

## 6. From possible factors to a research study

A **factor** is a characteristic or measurement a team wants to investigate. Depending on the question and available, approved data, candidates could include prior health-care use, travel distance, or other clinical and social characteristics. These are examples, not a claim that any particular factor predicts visits in a specific community.

A sensible process is to:

1. Define the outcome: for example, whether a person has an emergency department visit within a specified period. Agree on when the prediction would be made and how it might be used.
2. Review literature and consult clinicians, researchers, patients, and community partners to propose candidate factors.
3. Check whether the data are available, permitted, reliable, representative, and known **at the time of prediction**. Using information recorded after the event can make a model appear misleadingly accurate; this is called *data leakage*.
4. Study associations and test models using appropriate methods. Distinguish association from causation and consider missing data, confounding, and differences between hospitals.
5. Review findings with domain experts, including whether the factors make sense and whether their use could cause harm or reinforce existing disparities.

## 7. Classification and prediction

A **classification model** predicts a category. For example, a research model might estimate whether an emergency visit will occur within a defined period: yes or no. A **prediction model** may instead output a probability, such as an estimated chance of a visit. Other models predict a number, such as the number of visits expected in a period.

A prediction is an estimate for a defined population and use. It does not mean an individual definitely will or will not visit the emergency department, and it should not be used on its own to deny care or make other consequential decisions.

Models can make different kinds of mistakes: a **false positive** predicts a visit that does not occur, while a **false negative** misses a visit that does occur. The consequences depend on how the prediction is used. A model can appear accurate overall while performing poorly for certain groups or at a particular hospital.

**Evaluation matters:** Compare against a simple baseline; test on data not used for training; check performance, calibration, and error patterns across relevant populations and sites; and validate in the intended setting before considering real-world use. Clinical partners should help decide whether any benefit justifies the risks and workload.

## 8. Federated learning: learning across hospitals

In **federated learning**, participating hospitals or organizations train a shared model while keeping their raw data at their own sites. In a typical round, each site trains on its local data, sends a model update to a coordinator, and receives an updated shared model. The process repeats.

```text
Hospital A: local data → model update ┐
Hospital B: local data → model update ├→ combine updates → shared model
Hospital C: local data → model update ┘
```

This approach may help organizations collaborate when pooling raw records is difficult. It does **not** make data automatically private: model updates can sometimes reveal information. The project would still need agreements, security and privacy protections, governance, technical infrastructure, and an assessment of whether federated learning is appropriate. Hospitals may collect data differently or serve different populations, so the shared model must be evaluated at each site as well as overall.

## 9. Questions to discuss together

- What clinical or operational decision are we trying to support, and who benefits?
- How exactly will we define an emergency visit, the population, and the prediction window?
- Which factors are clinically meaningful, available at prediction time, and appropriate to use?
- Whose data are missing or less representative, and how might that affect results?
- What happens after a prediction, and what are the consequences of a wrong one?
- What consent, institutional review, data-use agreements, security, and other approvals are needed?
- How will each hospital and its community participate in design, evaluation, and governance?
- What evidence would be needed before a tool could be considered for deployment?

## A few terms to remember

| Term | In everyday language |
| --- | --- |
| Model | A system that uses learned patterns to produce an output. |
| Training | The process of adjusting a model using data. |
| LLM | A language model that can generate and work with text. |
| CPT | Continued pretraining of a model on additional domain material. |
| Agent | A system that uses a model, instructions, and tools to pursue a task. |
| Classification | Predicting a category, such as yes or no. |
| Federated learning | Collaborative training that keeps raw data at participating sites. |
| Validation | Testing whether a model works as intended in a relevant setting. |

## Learn more

- [Elements of AI](https://www.elementsofai.com/) — an introduction for beginners.
- [Google Machine Learning Crash Course](https://developers.google.com/machine-learning/crash-course) — lessons on machine learning concepts.
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) — guidance on managing AI risks.

Questions or suggestions? [Open an issue](https://github.com/mcb1510/AI_overview/issues) so we can improve this resource together.
