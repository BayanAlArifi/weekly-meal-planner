# 🍲 Weekly Meal Planner: a Multi-Agent System

[Advanced Agentic AI Systems Engineering - SDAIA Academy](https://github.com/sdaiaacademy/agentic-ai/)

**Author:** Bayan AlArifi

## Project Overview

**Problem.** Planning a week of family dinners takes time. The meals should vary, suit each day, and follow the family's requests. The grocery list then has to match the plan.

**Target users.** Families who plan their meals and shop once a week.

**Why AI agents?** Requests are written in everyday language, such as "something light, and fish on Tuesday". The system has to understand the request, use tools, check its own work, and try again when the plan is not good enough.

**Why more than one agent?** Planning, shopping and reviewing are different jobs. Separating them keeps each prompt short, and the plan is checked by an agent that did not write it.

## Project Structure

```
├── weekly_meal_planner.ipynb   # The full system, a sample run, and the tests
├── requirements.txt            # Python packages
└── README.md
```

Running the notebook also creates `weekly_plan.json` (the approved plan) and `run_log.csv` (the execution log).

## Architecture Diagram

```mermaid
flowchart LR
    U(["User<br/>المستخدم"]) --> G["LangGraph workflow<br/>منسّق سير العمل"]
    G --> P["Planner agent<br/>وكيل التخطيط"]
    G --> S["Grocery agent<br/>وكيل المقاضي"]
    G --> R["Reviewer agent<br/>وكيل المراجعة"]
    P & S & R --> L[["Groq LLM<br/>النموذج اللغوي"]]
    P --> D[("Recipe database<br/>قاعدة الوصفات")]
    S --> C["Grocery calculator<br/>حاسبة المقاضي"]
    S & R --> K["Rule checker<br/>مدقق القواعد"]
    G --> O["Execution log<br/>سجل التشغيل"]
```

## Workflow Diagram

```mermaid
flowchart TD
    A([Request]) --> B{Guardrails}
    B -- unsafe or invalid --> X([Blocked])
    B -- ok --> C[1. Planner agent]
    C --> D[2. Grocery agent]
    D --> E[3. Reviewer agent]
    E --> F{Approved?}
    F -- no, with feedback --> C
    F -- no, after 3 plans --> Y([Failed])
    F -- yes --> H{Human approval}
    H -- yes --> I([Saved])
    H -- no --> J([Not saved])
```

- **Decision point:** the reviewer approves the plan or sends it back.
- **Reasoning pattern:** Reflection. The planner improves its plan using the reviewer's feedback, up to 3 plans.

## Agents and Their Roles

| Agent | Role | Tool |
|---|---|---|
| 🗓️ Planner | Chooses one dinner for each day | Recipe database (SQLite) |
| 🛒 Grocery | Prepares the grocery list, grouped by store section | Grocery calculator, rule checker |
| 🔎 Reviewer | Approves the plan or returns feedback | Rule checker |

The amounts are calculated in Python, not by the LLM.

## Security & Guardrails

- **Input validation:** rejects empty or very long requests and an invalid number of people
- **Prompt injection detection:** blocks known attack phrases in Arabic and English
- **PII masking:** hides emails and phone numbers before the request reaches the LLM
- **Human approval:** nothing is saved until a person approves it

## Monitoring & Logging

Every LLM call, tool call, decision, security check and error is recorded with its status and execution time.

## Testing

| Type | Test |
|---|---|
| Normal | A simple request for 2 people |
| Invalid input | Empty request, 0 people |
| Failure | Not enough recipes, model is down, a plan that breaks the rules |
| Security | Prompt injection in English and Arabic, PII masking |

The results are in the last cell of the notebook.

## Technologies & AI Tools Used

- Python, LangGraph, LangChain, SQLite, pandas, Google Colab
- `openai/gpt-oss-120b` through Groq
- Claude was used as an AI assistant to design and write the code and documentation

## Installation and Setup Instructions

1. Create a free API key at [console.groq.com/keys](https://console.groq.com/keys).
2. Open `weekly_meal_planner.ipynb` in Google Colab.
3. In Colab Secrets, add the key as `GROQ_API_KEY` and turn on notebook access.

The first cell installs the packages. To run it outside Colab, use `pip install -r requirements.txt`.

## How to Run the Project

1. Choose **Runtime → Run all**.
2. When the plan appears, type **نعم** to approve it.
3. To try another request, change this line:

```python
plan_week("نبي أكل متنوع، والسمك يوم الثلاثاء", people=4, avoid=["باذنجان"])
```

## Limitations

- The 14 recipes are sample data.
- Injection detection uses known phrases, so a new wording could pass it.
- `avoid` matches ingredient names only. It is not an allergy checker.

## Future Improvements

- Connect it to a full meal planning site with real recipes
- Use what is already in the fridge
- Add breakfast and lunch, and translate the plan
