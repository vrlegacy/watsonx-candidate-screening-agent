# watsonx Candidate Screening Agent

An AI agent for first-round candidate screening on IBM watsonx Orchestrate. It is based on the screening process in [TalentPulse AI](https://talent-pulse-ai.pages.dev).

**Status:** in development. This README describes the design. Code will be added as each part is built and tested.

## How it works

```mermaid
flowchart LR
    A[Candidate] --> B[watsonx Orchestrate agent]
    B --> C[FastAPI screening tool]
    C --> D[Watson Natural Language Understanding API]
    C --> E[Recruiter summary]
    E --> F[Recruiter decides]
```

1. The agent asks four questions: relevant work, a project, a problem solved and availability.
2. It sends the answers and the job's required skills to a FastAPI tool.
3. The tool uses the Watson Natural Language Understanding API to find the main topics.
4. It matches the answers to the required skills and keeps the answer that supports each match.
5. The recruiter gets a summary with evidence, skills not mentioned and follow-up questions.

## Tech stack

IBM watsonx Orchestrate, Watson Natural Language Understanding API, Python, FastAPI, OpenAPI, Pytest

## Responsible AI rules

- The recruiter makes every decision. The agent never accepts, rejects or ranks anyone.
- The agent says it is an AI assistant.
- It never asks about age, gender, religion, caste, health, marital status or family.
- Testing uses made-up candidates only.

## Roadmap

- [x] Define the screening process and agent design
- [ ] Publish the FastAPI screening tool and tests
- [ ] Deploy the API
- [ ] Connect the agent in watsonx Orchestrate
- [ ] Record results for 10 test candidates
- [ ] Add screenshots and a demo
