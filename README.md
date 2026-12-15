# HR Follow-up Agent (n8n + NVIDIA LLM)

An n8n workflow that finds my job-application and referral emails sent to recruiters, drafts a follow-up with an NVIDIA LLM, and sends it **only after I approve**. Replies stay inside the original Gmail thread, and every send is logged to Google Sheets.

> **Status:** logic tested offline (selection rules, reply validation, threaded MIME, sheet rows). Live end-to-end run in progress. Not yet used for production outreach at scale.

---

## Architecture

```mermaid
flowchart LR
    T[Daily trigger<br/>11:00 IST] --> C[Config<br/>emails, labels, model]
    C --> F[Fetch sent mail<br/>last 30 days]
    F --> S{Select due<br/>follow-ups}
    S -- none --> X((stop))
    S -- due threads --> L[NVIDIA LLM<br/>draft per thread]
    L --> V[Validate reply<br/>+ template fallback]
    V --> A[[One approval email<br/>Approve / Disapprove]]
    A -- Approve --> M[Build threaded<br/>MIME reply]
    A -- Disapprove or no answer --> K[Label thread<br/>FU-Skipped]
    M --> G[Gmail send<br/>in original thread]
    G -- success --> AL[Apply FU1 / FU2 label]
    G -- error --> E[Log Failed]
    AL --> Z[Log Sent to Google Sheets]
    E --> Z
```

### Send sequence

```mermaid
sequenceDiagram
    autonumber
    participant Cron as n8n schedule
    participant Gmail as Gmail API
    participant LLM as NVIDIA API
    participant Me as Me (approver)
    participant HR as Recruiter
    participant Sheet as Google Sheets

    Cron->>Gmail: Fetch sent mail, last 30 days
    Gmail-->>Cron: Messages and threads
    Note over Cron: Select threads by rule<br/>(timing, weekends, replies, bounces)
    Cron->>LLM: Prompt built from my original email
    LLM-->>Cron: Draft (checked, or template fallback)
    Cron->>Gmail: Approval email with all drafts
    Gmail-->>Me: One approval request
    Me-->>Gmail: Approve or Disapprove
    alt Approved
        Cron->>Gmail: Send reply in original thread
        Gmail-->>HR: Follow-up
        Cron->>Gmail: Apply FU label to thread
        Cron->>Sheet: Row with Status Sent
    else Disapproved
        Cron->>Gmail: Label threads FU-Skipped
    end
```

---

## Decision rules

| Rule | Behaviour |
|---|---|
| **Follow-up #1** | 1 day after the application. If sent after 5 PM IST, 2 days. |
| **Follow-up #2** | 2 days after follow-up #1. |
| **Weekends** | No sends on Saturday or Sunday. Due dates falling on a weekend roll to Monday. |
| **Replies** | Any human reply in the thread stops follow-ups for that thread. |
| **Auto-replies** | Out-of-office messages do not count as a reply. |
| **Bounces** | A bounce from mailer-daemon or postmaster stops the thread. |
| **Application detection** | Subject or body must mention application, resume, CV or referral. |
| **Email type** | `referral` if the original says referral or "refer me". Otherwise `resume_consideration`. |
| **Declined** | Threads are labelled `FU-Skipped` and excluded from later runs. |

## Reply validation

Each LLM draft is checked before it reaches the approval email:

| Check | Fails when |
|---|---|
| Greeting | Does not begin with the required "Dear/Hi Name," line |
| Markup | Contains brackets, braces, markdown, a subject line, or "as an AI" |
| Structure | Fewer paragraphs than required (3 for #1, 2 for #2) |
| Length | Outside 60–220 words (#1) or 25–90 words (#2) |
| Figures | Contains a number not in the original email (small counts up to 10 are allowed) |
| Empty or error | The model call failed or returned nothing |

A failed draft is replaced by a template, and the approval email marks it `[template used: reason]`. Nothing is sent without approval either way.

---

## Workflow nodes

| Node | Type | Purpose |
|---|---|---|
| Daily Trigger | Schedule | Runs at 11:00 IST every day; weekends exit early |
| Config | Set | All editable values in one place |
| Fetch Recent Gmail Threads | Gmail | Sent mail from the last 30 days, excluding labelled threads |
| Select Due Follow-ups | Code | Applies the decision rules |
| Draft Follow-up via NVIDIA LLM | HTTP Request | One chat-completion call per thread, with retries |
| Format Follow-ups & Build Digest | Code | Cleans, validates, falls back, builds the approval digest |
| Request Email Approval | Gmail (send and wait) | One approval email, Approve or Disapprove |
| Check Approval Decision | IF | Branches on approval |
| Build Raw MIME Reply | Code | Builds a reply with In-Reply-To and References headers |
| Send Threaded Follow-up | HTTP Request | Sends via the Gmail API, with an error output |
| Apply Follow-up Label | Gmail | Marks the thread FU1 or FU2 |
| Format Sent Row / Format Failed Row | Code | Shapes the sheet record |
| Log Follow-up to Google Sheets | Google Sheets | Upserts by Key, so reruns do not duplicate rows |
| Expand Skipped Threads / Label Skipped Threads | Code, Gmail | Labels declined threads `FU-Skipped` |

## Sheet columns

`Key · Sent On · Company · Role · To · Email Type · Follow-up # · Thread ID · Original Subject · Follow-up Text · Status`

Key is `threadId-FU<stage>`. Status is `Sent` or `Failed`.

---

## Setup

1. **Import** `workflows/Follow-up_Agent_v3.json` into n8n (Workflow → Import from file).
2. **Credentials:** select your Gmail account (several nodes), Google Sheets, and an HTTP Header Auth credential named `Authorization: Bearer <NVIDIA key>` on the draft node.
3. **Gmail credential:** under HTTP Request domains, allow `gmail.googleapis.com`.
4. **Labels:** create `FU-Skipped` in Gmail. Paste the IDs of `FU-Skipped`, `FU1-Drafted` and `FU2-Drafted` into the Config node.
5. **Config:** set your email, approval email, sheet, and model ID (check the model page on build.nvidia.com).
6. **Error workflow:** set one in Workflow Settings so failed runs send an alert.
7. **Test:** run once with **Disapprove**. Nothing is sent or labelled. Check the draft text, then approve for real.

## Repository layout

```
.
├── README.md
├── .gitignore
├── docs/                 # screenshots (add your own)
└── workflows/
    └── Follow-up_Agent_v3.json
```

## Design choices

- **Human approval before any send.** Cheaper than fixing a bad email after it lands.
- **Threaded replies** use the Gmail reply headers, so the follow-up sits under the original application.
- **Idempotent state:** labels track what was sent. The sheet upserts by key.
- **Degrades safely:** a bad or failed LLM output becomes a template, not a missing follow-up.
- **Time handling** runs in IST explicitly, not the server's timezone.

## Limitations and next steps

- Timeout behaviour of the approval step is not yet verified. An unanswered approval may end the run instead of taking the "declined" path.
- No reply tracking yet. Planned: a daily check that records Replied / No reply / Bounced in the sheet, and a reply-rate summary by email type and follow-up stage.
- Planned: an LLM judge for faithfulness, and A/B testing of two prompt styles.

## Tech

n8n Cloud · Gmail API · Google Sheets API · NVIDIA NIM chat completions · JavaScript (Code nodes)

## Author

Dhananjay Kumar Sharma · MCA, Patna University · M.Sc Computer Science (AI/ML), Woolf University
