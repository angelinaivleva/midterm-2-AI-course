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

Chosen design (agent / workflow / hybrid):

(Your decision, using cost, intervals, the invoice types and reliability. Say what you give up.)

## Part 2: The harness that says no

### 2a. What the current rules decide

| call | decision (allow / ask / deny) |
|---|---|
| C01 | |
| C02 | |
| C03 | |
| C04 | |
| C05 | |
| C06 | |
| C07 | |
| C08 | |
| C09 | |
| C10 | |
| C11 | |
| C12 | |
| C13 | |
| C14 | |
| C15 | |

### 2b. Two calls that should never have been allowed

Incident 1, call id:
Incident 1, rule change:

Incident 2, call id:
Incident 2, rule change:

### 2c. Memo to the chief financial officer (at most 250 words)

## Part 3: Explain your own numbers

### Q1

Number:
Why (at most 40 words):

### Q2

Number:
Why (at most 40 words):

### Q3

Number:
Why (at most 40 words):

### Q4

Number:
Why (at most 40 words):

### Q5

Number:
Why (at most 40 words):
