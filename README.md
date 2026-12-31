# My AI Footprint: How I Use Claude and Gemini as a Student

**DSA 210 – Introduction to Data Science · Term Project · Deniz Çakmak**

I exported my own conversation history from two AI assistants, **Claude** and **Gemini**, and analysed 1,538 messages I wrote between November 2025 and December 2026. The goal: find out *when* I use AI, *what for*, and whether exam periods change my behaviour.

---

## Motivation

AI assistants became part of my daily routine as a student almost without me noticing. I wanted to look at my own usage with data instead of guessing: Do I really lean on AI more during exams? Do I use different assistants for different jobs? How did my habits change over the year?

## Research questions

1. When during the day, week and year do I use AI assistants?
2. Do I use AI more during exam periods than during normal periods?
3. Do I use Claude and Gemini for different kinds of tasks?
4. Does *what* I use AI for change during exam periods?

## Data

| Source | How it was obtained | Messages (mine) | Conversations | Period |
|---|---|---|---|---|
| Claude | Account data export (`conversations.json`) | 1,005 | 144 | Mar 2026 – Dec 2026 |
| Gemini | Google Takeout → My Activity → Gemini Apps (`MyActivity.json`) | 533 | 100 | Nov 2025 – Dec 2026 |
| Academic calendar | My own exam dates (spring and fall 2026) | – | – | – |

Only messages **I wrote** are analysed; the assistants' replies are excluded.

**Privacy.** The raw exports contain full conversation text, so they are **not** in this repository (see `.gitignore`). The repository only contains `data/processed/messages.csv` (timestamp, tool, conversation id, message length, attachment flag — no text) and `data/processed/conversation_topics.csv` (conversation id and topic label).

## Methods

**1. Data preparation** (`01_data_preparation.ipynb`)
Both exports were parsed into one message-level table. Timestamps were converted to Istanbul time and features were added: date, month, hour, weekday, message length and whether a file or photo was attached.

**2. Exploratory data analysis** (`02_eda.ipynb`)
Monthly, hourly and weekday distributions; message length and attachment share per tool.

**3. Exam periods vs. normal periods** (`03_hypothesis_tests.ipynb`)
Exam periods were defined from my exam dates, including roughly 10 days of preparation before each exam window (I usually start studying 7–10 days before). For every day between 1 March and 24 December 2026, I counted my messages (days without messages count as 0).
- *H0:* daily message counts have the same distribution in exam and normal periods.
- *H1:* daily message counts are higher in exam periods (one-sided).

Daily counts are heavily right-skewed with many zero days, so the **Mann-Whitney U test** was used as the main test, with **Welch's t-test** as a check. The test was repeated for each tool separately.

**4. Topic classification and chi-square tests** (`04_topics.ipynb`)
Every conversation was given one of four topics: *Coursework & Exams*, *Assignments & Projects*, *Career*, *Personal*. Conversations were first labelled automatically with keyword rules applied to the conversation title and my first three messages. All 244 labels were then **reviewed by hand** and 20 were corrected, which means the rules were **91.8% accurate**. Chi-square tests of independence were used to check whether topic depends on the tool and on the period.

## Findings

### 1. My AI use has a clear rhythm

![Messages per month](figures/01_monthly_messages.png)

- April 2026 is the busiest month (363 messages), followed by November and December.
- I mostly use AI in the afternoon and evening. The busiest hours are **18:00**, 22:00 and 15:00, and there is almost no activity between 02:00 and 07:00.
- My messages to Claude are about twice as long as my messages to Gemini (median 45 vs. 23 characters). In contrast, half of my Gemini messages include a photo or file, compared with 36% for Claude. I often send Gemini a photo of a question with a short prompt.

![Messages by hour](figures/02_hourly_messages.png)

### 2. I use AI about 2.5× more during exam periods

![Weekly messages with exam periods](figures/04_weekly_exam_periods.png)

| | Days | Mean messages per day | Median |
|---|---|---|---|
| Exam periods | 104 | **8.5** | 4 |
| Normal periods | 195 | **3.3** | 0 |

Mann-Whitney U: p = 8.1 × 10⁻⁷ (Welch's t-test: p = 4.9 × 10⁻⁵) → **H0 is rejected.**

Looking at each tool separately, the effect is much stronger for Gemini:

| Tool | Exam periods (mean per day) | Normal periods (mean per day) | p-value |
|---|---|---|---|
| Claude | 4.5 | 2.7 | 3.0 × 10⁻⁵ |
| Gemini | 4.0 | 0.6 | 4.9 × 10⁻⁵ |

I use Claude regularly throughout the year. I used Gemini almost only when exams were coming.

### 3. Claude and Gemini have different jobs

![Topic mix per assistant](figures/05_topics_by_tool.png)

| Topic | Claude | Gemini |
|---|---|---|
| Coursework & Exams | 56.8% | 77.5% |
| Career | 23.0% | 1.2% |
| Personal | 15.2% | 21.3% |
| Assignments & Projects | 5.0% | 0.0% |

Chi-square test (topic × tool): χ² = 161.3, df = 3, p = 9.4 × 10⁻³⁵ → topic is **not** independent of the tool. Almost all of my career-related work (CV, applications, internship) happened in Claude.

### 4. During exams, AI becomes almost purely a study tool

| Topic | Exam periods | Normal periods |
|---|---|---|
| Coursework & Exams | **87.3%** | 32.7% |
| Career | 3.6% | 31.5% |
| Personal | 6.4% | 31.8% |
| Assignments & Projects | 2.8% | 4.0% |

Chi-square test (topic × period): χ² = 502.2, df = 3, p = 1.6 × 10⁻¹⁰⁸. In normal periods my usage is spread evenly across coursework, career and personal topics. During exams, almost everything is about coursework.

### 5. Connecting the data to my year

- **Spring 2026 – switching from Gemini to Claude for studying.** In April, most of my coursework messages went to Gemini (245 vs. 97 for Claude). In May, during the second midterm period, I studied almost entirely with Claude (170 vs. 0). I briefly went back to Gemini for the June finals (91 messages), and after that I stopped using it for coursework. In the fall semester, Gemini mostly handled personal tasks.
- **July peak:** I started my summer internship. Messages that month were about career and personal topics, with almost no coursework.
- **September peak:** I prepared my internship presentation at school. 97 of my 101 Claude messages that month were career-related.
- **Quiet first midterm period (late March – early April):** At that time I was still mostly using ChatGPT, and I was using AI less overall.

## Limitations

- **Missing ChatGPT data.** I used ChatGPT during the first spring midterm period, and that data is not included. As a **sensitivity check**, the exam-period test was repeated starting from 9 April, leaving that period out. The difference became *larger* (10.3 vs. 3.5 messages per day, p = 1.6 × 10⁻⁸), so the main result does not depend on this gap.
- **One person, one year.** This is a study of my own behaviour; the results describe me and are not meant to generalise.
- **Days are not fully independent.** Usage on one day is related to the days around it, which makes the p-values somewhat optimistic. The size of the effect is large enough that the conclusion is unlikely to change.
- **Rule-based topics.** Keyword rules are simple. Every label was checked by hand, but the topic boundaries (for example, coursework vs. assignments) still involve my judgement.
- **Message counts are not effort.** A long message and a one-word follow-up both count as one message.

## Repository structure

```
├── 01_data_preparation.ipynb   # parse both exports into one table
├── 02_eda.ipynb                # exploratory analysis and figures
├── 03_hypothesis_tests.ipynb   # exam vs. normal periods (Mann-Whitney U, Welch t-test)
├── 04_topics.ipynb             # topic classification and chi-square tests
├── data/
│   ├── raw/                    # personal exports – NOT in the repo (.gitignore)
│   └── processed/              # shareable tables without message text
└── figures/                    # all figures used in this README
```

To reproduce the analysis with your own data, place your Claude export at `data/raw/claude/conversations.json` and your Gemini Takeout file at `data/raw/gemini/MyActivity.json`, then run the notebooks in order. You will need to change the exam dates in notebooks 03 and 04 to match your own calendar.

**Tools:** Python, pandas, matplotlib, SciPy, Jupyter Notebook.
