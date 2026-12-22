# Day 6 – Job 1: Where Does the Time Go, and What Would We Save?

Objective

The purpose of Job 1 is to analyse Meridian Mutual's claims-processing data and identify where processing time is spent. The analysis separates actual working time from waiting time, compares different claim paths, checks supervisor approvals, measures time spent on each processing step, and estimates the potential benefit of removing unnecessary steps.

The results help the business decide whether process improvements could reduce claim-processing time before introducing AI.

2. Initial Claim Log Review

cd ~/fde/days/day-06
source ~/day6env/bin/activate
git pull
Already up to date.

SELECT *
FROM log
WHERE claim_id = 'C-1001'
ORDER BY started_at;

(day6env) sindhuja_ch2000@cloudshell:~/fde/days/day-06$ python3 ask.py queries/1_look.sql
┌──────────┬────────────┬────────────┬─────────────────────┬────────────┬─────────────────────┬─────────────────────┐
│ claim_id │ claim_type │ amount_inr │        step         │  done_by   │     started_at      │      ended_at       │
│ varchar  │  varchar   │   int64    │       varchar       │  varchar   │      timestamp      │      timestamp      │
├──────────┼────────────┼────────────┼─────────────────────┼────────────┼─────────────────────┼─────────────────────┤
│ C-1001   │ motor      │      95000 │ Claim received      │ system     │ 2026-11-02 10:27:00 │ 2026-11-02 10:27:00 │
│ C-1001   │ motor      │      95000 │ Data entry          │ handler    │ 2026-11-02 10:56:00 │ 2026-11-02 11:09:00 │
│ C-1001   │ motor      │      95000 │ Policy check        │ handler    │ 2026-11-02 11:11:00 │ 2026-11-02 11:27:00 │
│ C-1001   │ motor      │      95000 │ Document check      │ handler    │ 2026-11-02 11:31:00 │ 2026-11-02 11:36:00 │
│ C-1001   │ motor      │      95000 │ Assessment          │ handler    │ 2026-11-02 12:03:00 │ 2026-11-02 12:16:00 │
│ C-1001   │ motor      │      95000 │ Supervisor approval │ supervisor │ 2026-11-02 13:07:00 │ 2026-11-02 13:11:00 │
│ C-1001   │ motor      │      95000 │ Payment instruction │ handler    │ 2026-11-02 13:19:00 │ 2026-11-02 13:24:00 │
│ C-1001   │ motor      │      95000 │ Customer letter     │ handler    │ 2026-11-02 13:33:00 │ 2026-11-02 13:41:00 │
└──────────┴────────────┴────────────┴─────────────────────┴────────────┴─────────────────────┴─────────────────────┘



This log shows the sequence of steps, who performed each step, and the start and end timestamps. The difference between a step's start and end time is its working duration. The gap between one step ending and the next step starting is waiting time.

For example, Data entry took 13 minutes (10:56–11:09). The next step, Policy check, started at 11:11, so the gap was 2 minutes.

3. Work Time vs Waiting Time

Command:
WITH steps AS (
    SELECT
        claim_id, step, started_at, ended_at,
        LAG(ended_at) OVER (PARTITION BY claim_id ORDER BY started_at) AS previous_step_ended
    FROM log
),
per_claim AS (
    SELECT
        claim_id,
        SUM(date_diff('minute', started_at, ended_at))                       AS work_minutes,
        SUM(COALESCE(date_diff('minute', previous_step_ended, started_at), 0)) AS wait_minutes
    FROM steps
    GROUP BY claim_id
    HAVING COUNT(*) FILTER (WHERE step = 'Request missing documents') = 0
)
SELECT
    COUNT(*)                                   AS normal_claims,
    ROUND(AVG(work_minutes))                   AS avg_work_minutes,
    ROUND(AVG(wait_minutes))                   AS avg_wait_minutes,
    ROUND(AVG(work_minutes + wait_minutes))    AS avg_total_minutes,
    ROUND(100 * AVG(wait_minutes) / AVG(work_minutes + wait_minutes)) AS percent_waiting
FROM per_claim;


(day6env) sindhuja_ch2000@cloudshell:~/fde/days/day-06$ cloudshell edit queries/4_work_vs_wait.sql
(day6env) sindhuja_ch2000@cloudshell:~/fde/days/day-06$ python ask.py queries/4_work_vs_wait.sql
┌───────────────┬──────────────────┬──────────────────┬───────────────────┬─────────────────┐
│ normal_claims │ avg_work_minutes │ avg_wait_minutes │ avg_total_minutes │ percent_waiting │
│     int64     │      double      │      double      │      double       │     double      │
├───────────────┼──────────────────┼──────────────────┼───────────────────┼─────────────────┤
│           156 │             77.0 │            116.0 │             193.0 │            60.0 │
└───────────────┴──────────────────┴──────────────────┴───────────────────┴─────────────────┘


The average end-to-end processing time for these 156 claims is **193 minutes (3 hours 13 minutes)**.

Employees spend an average of 77 minutes actively working on a claim, while the claim spends an average of 116 minutes waiting between steps.

Waiting accounts for 60% of the total processing time. This indicates that delays between activities are a major contributor to the overall claim-processing time.

4. Comparison of Claim Paths

Command:
WITH per_claim AS (
    SELECT
        claim_id,
        CASE
            WHEN COUNT(*) FILTER (WHERE step = 'Request missing documents') > 0 THEN 'missing documents'
            WHEN COUNT(*) FILTER (WHERE step = 'Sent back by supervisor') > 0   THEN 'sent back by supervisor'
            ELSE 'normal'
        END AS path,
        date_diff('minute', MIN(started_at), MAX(ended_at)) AS total_minutes
    FROM log
    GROUP BY claim_id
)
SELECT
    path,
    COUNT(*)                         AS claims,
    ROUND(AVG(total_minutes) / 60, 1) AS avg_total_hours
FROM per_claim
GROUP BY path
ORDER BY claims DESC;


 cloudshell edit queries/5_exceptions.sql
(day6env) sindhuja_ch2000@cloudshell:~/fde/days/day-06$ python ask.py queries/5_exceptions.sql
┌─────────────────────────┬────────┬─────────────────┐
│          path           │ claims │ avg_total_hours │
│         varchar         │ int64  │     double      │
├─────────────────────────┼────────┼─────────────────┤
│ normal                  │    144 │             3.1 │
│ missing documents       │     44 │            64.5 │
│ sent back by supervisor │     12 │             4.4 │
└─────────────────────────┴────────┴─────────────────┘

(day6env) sindhuja_ch2000@cloudshell:~/fde/days/day-06$ 
- Normal claims take an average of 3.1 hours.
- Claims with missing documents take an average of 64.5 hours. This is substantially longer than the normal path and is a major source of delay.
- Claims sent back by a supervisor take an average of 4.4 hours, indicating additional time associated with rework.

The three path counts add up to 200. These are path categories reported by this query; they should not be treated as mutually exclusive without checking how the SQL defines each path.

## 5. Supervisor Approval Check

SELECT
    CASE WHEN amount_inr > 100000 THEN 'above 1 lakh' ELSE '1 lakh or less' END AS claim_size,   -- TODO: the limit, in rupees
    COUNT(DISTINCT claim_id) AS claims_signed_by_supervisor
FROM log
WHERE step IN ('Supervisor approval', 'Sent back by supervisor')
GROUP BY claim_size;

Command:
python3 ask.py queries/6_supervisor.sql
┌────────────────┬─────────────────────────────┐
│   claim_size   │ claims_signed_by_supervisor │
│    varchar     │            int64            │
├────────────────┼─────────────────────────────┤
│ above 1 lakh   │                          34 │
│ 1 lakh or less │                         166 │
└────────────────┴─────────────────────────────┘
Interpretation

The procedure states that supervisor approval is required only for claims above ₹1 lakh. However, the query reports **166 supervisor-signed claims of ₹1 lakh or less**.

This suggests that supervisor approvals may be happening for claims that do not require them under the stated procedure. The process and the underlying records should be checked to confirm why these approvals occurred.

Removing unnecessary approvals, if confirmed, could reduce workload and delays.

## 6. Work Hours by Processing Step in November
SELECT
    step,
    done_by,
    COUNT(*)                                                           AS times_done,
    ROUND(SUM(date_diff('minute', started_at, ended_at)) / 60, 1)      AS work_hours_in_november
FROM log
GROUP BY step, done_by
ORDER BY work_hours_in_november DESC;

Command:
day6env) sindhuja_ch2000@cloudshell:~/fde/days/day-06$ python3 ask.py queries/7_hours.sql
┌───────────────────────────┬────────────┬────────────┬────────────────────────┐
│           step            │  done_by   │ times_done │ work_hours_in_november │
│          varchar          │  varchar   │   int64    │         double         │
├───────────────────────────┼────────────┼────────────┼────────────────────────┤
│ Assessment                │ handler    │        214 │                   65.2 │
│ Data entry                │ handler    │        200 │                   56.0 │
│ Policy check              │ handler    │        200 │                   46.8 │
│ Document check            │ handler    │        244 │                   31.2 │
│ Customer letter           │ handler    │        200 │                   29.9 │
│ Payment instruction       │ handler    │        200 │                   16.8 │
│ Supervisor approval       │ supervisor │        200 │                   13.5 │
│ Request missing documents │ handler    │         44 │                    4.6 │
│ Sent back by supervisor   │ supervisor │         14 │                    0.9 │
│ Claim received            │ system     │        200 │                    0.0 │
└───────────────────────────┴────────────┴────────────┴────────────────────────┘
  10 rows                                                            4 columns
```

### Interpretation

Assessment uses the most employee time, at **65.2 hours** in November. Data entry is the second-largest activity, using **56.0 hours**.

Data entry is a potential improvement area because customer information may already be available from the submitted form. If employees are re-entering the same information, that work may be avoidable.

 7. Estimated Impact of Process Changes

WITH steps AS (
    SELECT
        claim_id, step, amount_inr, started_at, ended_at,
        date_diff('minute', started_at, ended_at) AS work_minutes,
        COALESCE(date_diff('minute',
                 LAG(ended_at) OVER (PARTITION BY claim_id ORDER BY started_at),
                 started_at), 0)                   AS wait_minutes
    FROM log
),
marked AS (
    SELECT
        *,
        CASE
            WHEN step = 'Data entry' THEN true                                        -- TODO 1: the retyping step, spelled exactly as in query 7
            WHEN step IN ('Supervisor approval', 'Sent back by supervisor')
                 AND amount_inr <=100000 THEN true                              -- TODO 2: the limit, in rupees, no commas
            ELSE false
        END AS removed
    FROM steps
),
per_claim AS (
    SELECT
        claim_id,
        SUM(work_minutes + wait_minutes)                                AS today_minutes,
        SUM(work_minutes + wait_minutes) FILTER (WHERE NOT removed)     AS new_minutes
    FROM marked
    GROUP BY claim_id
    HAVING COUNT(*) FILTER (WHERE step = 'Request missing documents') = 0
)
SELECT
    COUNT(*)                                                   AS claims,
    ROUND(AVG(today_minutes))                                  AS today_avg_minutes,
    ROUND(AVG(new_minutes))                                    AS new_avg_minutes,
    ROUND(100 * (1 - AVG(new_minutes) / AVG(today_minutes)))   AS percent_faster
FROM per_claim;
The query models two proposed changes:
1. Remove the Data entry step.
2. Remove supervisor approval for claims of ₹1 lakh or less, in line with the stated procedure.



python ask.py queries/8_to_be.sql
┌────────┬───────────────────┬─────────────────┬────────────────┐
│ claims │ today_avg_minutes │ new_avg_minutes │ percent_faster │
│ int64  │      double       │     double      │     double     │
├────────┼───────────────────┼─────────────────┼────────────────┤
│    156 │             193.0 │           111.0 │           42.0 │
└────────┴───────────────────┴─────────────────┴────────────────┘

 Interpretation

The model reduces the average processing time from **193 minutes to 111 minutes**.

Estimated time saved per claim:

**193 − 111 = 82 minutes**

The model estimates a **42% reduction** in average processing time for the 156 claims analysed.


## 9. Key Findings for the COO

1. The 156 claims analysed take an average of193 minutes (3 hours 13 minutes)**.
2. 60% of the processing time is waiting time, compared with 40% active work time.
3. Missing-document claims take an average of 64.5 hours**, making document completeness a major issue to investigate.
4. The supervisor query reports **166 approvals for claims of ₹1 lakh or less, even though the stated procedure says these claims do not require supervisor approval.
5. Data entry consumes 56.0 employee hours in November, the second-highest amount of time among the listed steps.
tion.


Day 6 – Job 2: Build the New Claim Flow
 
Flow.py:

"""Meridian's new claim flow, written as code.

A state machine is a list of states and a list of allowed moves between them.
Anything that is not on the list is refused. That is what makes it safe:
the software, not a person's memory, stops a claim from jumping to "Paid".

You fill in the blanks marked TODO. Then run:  python3 flow/check_flow.py
"""

STATES = [
    "Received",
    "Documents incomplete",
    "Ready for assessment",
    "Awaiting supervisor",
    "Approved",
    "Rejected",
    "Paid",
]

# Claims above this amount need the supervisor. Claims of this amount or less do not.
SUPERVISOR_LIMIT_INR = 100000

# Every allowed move: (from state, to state, who may trigger it).
# "Who" is written in brackets, like ("code",) or ("code", "AI"),
# because some moves can be triggered by more than one kind:
#   "person" = a human decides. Use it for money and approvals.
#   "code"   = a fixed rule in the software, for a plain fact (a document arrived, Finance confirmed).
#   "AI"     = a model reads messy text and suggests the move. Never for approving or paying.
ALLOWED_MOVES = [
    ("Received",             "Documents incomplete", ("code", "AI")),
    ("Received",             "Ready for assessment", ("code", "AI")),
    ("Documents incomplete", "Ready for assessment", ("code",)),
    ("Ready for assessment", "Approved",             ("person",)),
    ("Ready for assessment", "Awaiting supervisor",  ("code",)),
    ("Ready for assessment", "Rejected",             ("person",)),
    ("Awaiting supervisor",  "Approved",             ("person",)),
    ("Awaiting supervisor",  "Ready for assessment", ("person",)),
    ("Approved",             "Paid",                 ("code",)),
]


def can_move(from_state, to_state, who, amount_inr):
    """Says whether one move is allowed. Returns (True or False, the reason in plain words)."""

    # Rule 1: both states must exist.
    if from_state not in STATES or to_state not in STATES:
        return False, "unknown state"

    # Rule 2: the move must be on the list, and this kind of trigger must be allowed for it.
    for allowed_from, allowed_to, allowed_who in ALLOWED_MOVES:
        if allowed_from == from_state and allowed_to == to_state:
            if isinstance(allowed_who, str):  # ("code") without the comma still works
                allowed_who = (allowed_who,)
            if who not in allowed_who:
                return False, f"{who} may not trigger this move"
            break
    else:  # the loop ended without finding the move
        return False, "this move is not in the flow"

    # Rule 3: a big claim may not skip the supervisor.
    if from_state == "Ready for assessment" and to_state == "Approved" and amount_inr > SUPERVISOR_LIMIT_INR:
        return False, "above Rs 1 lakh: it must go to the supervisor first"

    # Rule 4: a small claim must never wait for the supervisor.
    if from_state == "Ready for assessment" and to_state == "Awaiting supervisor" and amount_inr <= SUPERVISOR_LIMIT_INR:
        return False, "Rs 1 lakh or less: it does not need supervisor approval"

    return True, "allowed"


python3 flow/check_flow.py
PASS  Received -> Ready for assessment, by code, Rs 50000: expected allowed, got: allowed
PASS  Received -> Documents incomplete, by AI, Rs 50000: expected allowed, got: allowed
PASS  Documents incomplete -> Ready for assessment, by code, Rs 50000: expected allowed, got: allowed
PASS  Ready for assessment -> Approved, by person, Rs 80000: expected allowed, got: allowed
PASS  Ready for assessment -> Approved, by AI, Rs 80000: expected refused, got: AI may not trigger this move
PASS  Ready for assessment -> Approved, by person, Rs 250000: expected refused, got: above Rs 1 lakh: it must go to the supervisor first
PASS  Ready for assessment -> Awaiting supervisor, by code, Rs 250000: expected allowed, got: allowed
PASS  Ready for assessment -> Awaiting supervisor, by code, Rs 60000: expected refused, got: Rs 1 lakh or less: it does not need supervisor approval
PASS  Ready for assessment -> Awaiting supervisor, by code, Rs 100000: expected refused, got: Rs 1 lakh or less: it does not need supervisor approval
PASS  Ready for assessment -> Approved, by person, Rs 100000: expected allowed, got: allowed
PASS  Awaiting supervisor -> Ready for assessment, by person, Rs 250000: expected allowed, got: allowed
PASS  Approved -> Paid, by code, Rs 80000: expected allowed, got: allowed
PASS  Approved -> Paid, by AI, Rs 80000: expected refused, got: AI may not trigger this move
PASS  Received -> Paid, by code, Rs 5000: expected refused, got: this move is not in the flow

14 of 14 tests pass.
(day6env) sindhuja_ch2000@cloudshell:~/fde/days/day-06$ ^C
(day6env) sindhuja_ch2000@cloudshell:~/fde/days/day-06$ python3 flow/check_flow.py

Day 6 – Job 3: Can AI Read Meridian's Claims?Set up Google AI Studio
Open:
Google AI Studio – PlaygroundHere we are going to configure the AI model.

cloudshell edit ai-test/prompt.txt
cloudshell edit ai-test/my-test.md
cloudshell edit data/claim-documents/02-motor-signal.txt

Click Run.

Now compare the AI response with the original document.

output:

{
"claim_type": "motor",
"incident_date": "2026-11-09",
"amount_claimed_inr": 38500,
"amount_on_bill_or_estimate_inr": 38500,
"documents_missing": [],
"points_for_the_handler": [
"Third-party vehicle involved (driver Rohan Kulkarni, vehicle MH12 KX 4410) who reportedly accepted fault; no written admission or contact number for the third party is included, and potential subrogation/recovery may need review.",
"No police report (FIR) was filed because nobody was hurt, which meets the document requirement, though the account of third-party fault is uncorroborated.",
"The email states that the claim form, driving licence, RC, and 4 photos are attached, but only the garage estimate text is shown here; those attachments need to be checked (including policy MM-POL-10234 status and vehicle match to MH12 PN 7781)."
],
"one_line_summary": "Motor claim for Rs 38,500 after a third-party car hit Priya Nair's parked Hyundai i20 in Pune on 9 Nov 2026, matching the garage estimate with all required documents listed as attached."
}


