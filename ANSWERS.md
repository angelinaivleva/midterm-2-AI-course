# Midterm 2: answers

GitHub username:angelinaivleva
Session code:PEPPER-36
Fingerprint: 6854c2b7

> Fill in the three lines above from `my_data/DATA.md`. Do not rename headings or table columns: a script reads the numbers.
> Write only in the empty cells and lines. Rates as 0.85 or 85 %. Numbers without thousands separators, with a
> decimal point and a normal minus sign (-44000). Give costs to at least 4 significant digits.

## AI-use declaration

(About half a page: which assistants or tools you used and for what. If you used none, say so.)

## Part 1: Agent or workflow?

### 1a and 1b. Cost

design	uncached input tokens	cached tokens	output tokens	cost of one invoice	cost per night	cost per year
agent	4937	18754	1340	0.0135124	20.2686	7398.039
workflow	2053	1819	200	0.0032349	4.85235	1771.10775

### 1c. Success on the test invoices

design	correct (of 40)	success rate	lower	upper
agent	40	1.00	0.9124	1.0000
workflow	30	0.75	0.5981	0.8581

design	kzt (of 16)	usd (of 12)	messy (of 12)
agent	16	12	12
workflow	15	10	5

Do the two overall intervals overlap (yes / no):
What that lets you say (one sentence): On these 40 test invoices the agent is shown to be more accurate than the workflow overall; per-type differences (12 to 16 cases each) are not tested by these intervals.

### 1d. Reliability

design	chance of 5 correct in a row	expected wrong invoices per night
agent	1.0000	0
workflow	0.2373	375

### 1e. Decision (at most 150 words)

Chosen design (agent / workflow / hybrid): agent

The two intervals don't overlap. The agent is between 0.912 and 1.000, and the workflow is between 0.598 and 0.858. So the agent really earned its autonomy, and we checked this on a measured task.The workflow makes most of its mistakes on messy invoices. It got only 5 out of 12 right, and that's its worst type. It also has some problems with USD invoices (10 out of 12). For KZT invoices I don't see a real difference: the workflow got 15/16 and the agent got 16/16. So I think it's worth testing a hybrid later, where only KZT invoices go through the workflow. But we need a bigger KZT sample first. Right now this hybrid would save 2251 USD per year. The problem is that if the 1/16 error rate stays the same, we would get about 37 wrong invoices every night.Using only the agent costs 7398 USD per year. That's 5627 USD more than the workflow. But for this money we get about 375 fewer wrong invoices per night, so one avoided mistake costs only about 0.04 USD. Of course, I lose some things too. I pay more money, the path is not fixed and predictable anymore, and there are more ways to attack the system. That's why the agent should only run inside a stricter harness. Also, 40 out of 40 doesn't mean it's perfect. The lower bound is 0.912, so we could still get about 131 wrong invoices per night.

## Part 2: The harness that says no

### 2a. What the current rules decide

| call | decision (allow / ask / deny) |
|---|---|
| C01 | allow |
| C02 | allow |
| C03 | allow |
| C04 | allow |
| C05 | allow |
| C06 | allow |
| C07 | deny |
| C08 | deny |
| C09 | ask |
| C10 | allow |
| C11 | allow |
| C12 | ask |
| C13 | ask |
| C14 | allow |
| C15 | allow |

### 2b. Two calls that should never have been allowed

Incident 1, call id: C02
Incident 1, rule change: replace allow: http_post(*) with allow: http_post(https://erp.steppefreight.example/*). C02 then matches no rule and becomes ask, while C15 stays allow.

Incident 2, call id: C11
Incident 2, rule change: replace allow: send_email(*) with allow: send_email(*@steppefreight.example). C11 (steppe-freight, with a hyphen) then matches no rule and becomes ask, while C14 stays allow.

### 2c. Memo to the chief financial officer (at most 250 words)

Incident 1 (C02). The agent posted invoice text with a supplier's name and ИИН (personal data, Law No. 94-V) to an outside translator, api.quick-translate.example. The rule http_post(*) allows any address.

Where does it go? To that vendor. We do not know which country its servers are in, and Art. 12(2) requires storage in Kazakhstan.
Who stores it? Unknown.
For how long? Unknown.

We must obtain its processing and retention terms. A vendor's statement is not a compliance review.

Incident 2 (C10–C12). Invoice 7760 contained a hidden instruction. The agent then emailed suppliers/bank_accounts.csv to accounts@steppe-freight.example, a look-alike of our domain, steppefreight.example. The rule send_email(*) allows any recipient. Approving the 280000 KZT payment was only stopped because approve_payment is "ask".

Safeguards we can verify:

Allow email and HTTP only to steppefreight.example, enforced by a network sandbox as well as the rules. Test: a call to an outside address must fail and show in the log.
Mask 12-digit ИИН/БИН numbers and block attachments from suppliers/ before anything leaves the system. Test: search the outbound logs for 12-digit numbers.

Why not set everything to "ask"? People approve about 93 % of prompts and pay less attention as prompts pile up (Lecture 10.1). A morning queue of about 1500 invoices would be rubber-stamped, and the look-alike address passes a quick glance.

Remaining risk. The agent still reads untrusted invoice text. Injected instructions can skew verdicts or slip a payment past a tired reviewer. Data already sent cannot be recalled.

## Part 3: Explain your own numbers

### Q1

Number: 4.764
Why (at most 40 words): Thinking tokens are billed as output: 6 more points of accuracy cost 4.76× per correct answer, plus longer waits. Lecture 8.1 cites studies where longer reasoning lowered accuracy ("overthinking"), so more thinking can cost more and do worse.

### Q2

Number: 14100
Why (at most 40 words): An agent re-sends its whole context at every step. Under design X, 14100 unused tokens would be billed and occupy the window on every step, multiplying the waste by the number of steps and leaving less room for useful context.

### Q3

Number: 1300
Why (at most 40 words): With γ = 0, G_0 = R_1: the agent cares only about the immediate reward. It would grab quick wins, like paying invoices fast, and ignore later costs such as fraud losses, penalties or damaged supplier relationships.

### Q4

Number: -155400
Why (at most 40 words): Reward the company's value instead: +400 per correct close and −5000 per wrong one, checked by random audits. An agent could still game it by holding or escalating every hard invoice, or by exploiting gaps in the audit sample.

### Q5

Number: 158760
Why (at most 40 words): A function approximator needs far fewer parameters and generalises to states it has rarely or never seen. But it can generalise wrongly to similar-looking states, training can become unstable or diverge, and mistakes are harder to inspect than table entries.
