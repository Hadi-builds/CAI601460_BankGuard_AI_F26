# BankGuard AI - Banking Threat Detection Agent

## 1. Overview
BankGuard AI is a prototype cybersecurity monitoring agent developed for the Artificial Intelligence (CAI601460) course. The system inspects simulated banking login records, evaluates suspicious login frequency, and produces automated risk assessments.

## 2. Problem Statement
Financial platforms experience frequent brute-force and unauthorized login attempts. Reviewing authentication logs manually is slow and error-prone. This project automates the initial triage of failed login records by categorizing risk severity and generating concise incident notes.

## 3. Objectives
- Analyze simulated banking login attempts and IP activity.
- Classify login behavior into Low, Medium, and High risk levels.
- Automate incident reasoning using a state-based agent workflow.
- Generate structured security alerts for review.

## 4. Methodology & Architecture
The project uses a two-stage state graph workflow built in Python:
1. **Threat Classification Node:** Evaluates failed login thresholds to assign an initial risk level.
2. **Reasoning & Reporting Node:** Uses an LLM reasoning step to interpret the threat context and recommend mitigation steps.

## 5. Tools & Technologies
- Python 3
- LangGraph (State-based workflow orchestration)
- Google GenAI SDK (`gemini-2.5-flash`)
- Python-dotenv

## 6. Scope & Limitations
This is an academic prototype tested on simulated login records. It does not interface with live banking infrastructure or execute automated network blocks.
