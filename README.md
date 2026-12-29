# MeetingPro | AI Meeting-to-Task Workspace

**From meeting notes to trackable action items.**
회의록에서 담당자별 업무를 추출하고 확인·완료 상태를 관리하는 B2B 업무 관리 웹 앱 프로토타입입니다.

## Implemented features

- Account registration/sign-in and representative/employee role-based screens
- Analyze meeting notes to propose owner-assigned action items
- Save meeting records and associated tasks
- Task completion toggles, completion dashboard and meeting history
- Personal task view for employees and aggregate view for representatives

## Architecture

```mermaid
flowchart TD
  A[Meeting notes] --> B[Flask analysis endpoint]
  B --> C[LLM structured task extraction]
  C --> D[Review / save meeting]
  D --> E[(SQLite)]
  E --> F[Team dashboard]
  E --> G[My tasks]
```

**Stack:** Python, Flask, Flask-SQLAlchemy, SQLite, OpenAI API, Werkzeug, HTML/CSS/JS.

## Local setup / 로컬 실행

Requires Python 3 and your own OpenAI API key. API usage may incur charges.

```bash
git clone https://github.com/entermineasd/meetingpro.git
cd meetingpro
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
export OPENAI_API_KEY="your-api-key"
python app.py
```

Open the local URL printed by Flask. On a default configuration, use http://127.0.0.1:5000.

## Example workflow

1. Create test accounts with fictional company and worker names.
2. Enter a synthetic meeting note assigning tasks to those workers.
3. Analyze, inspect the proposed tasks and save the meeting.
4. Review each role's view and toggle the task completion state.

## Scope / 운영 범위

This is an independently developed prototype, not an audited production deployment. Use synthetic inputs for evaluation; do not submit real customer data or confidential documents to external AI services without permission. Model output can be inaccurate. Production use requires authorization, input validation, rate limits and security review.

Role-based screens are implemented; this is not a verified enterprise access-control or tenant-isolation system. Review authorization and authentication before deployment.

---
[All public projects / 전체 포트폴리오](https://github.com/entermineasd/portfolio/blob/main/PROJECTS.md)
