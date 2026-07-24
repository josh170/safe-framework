# SAFE: Security Awareness Framework Effectiveness

A framework for evaluating whether security awareness training actually
teaches anything. Written as my M.S. practicum in Cybersecurity Policy at
Georgia Tech (2025).

**[Read the full paper](./Jtjong_PUBP_6727_Practicum.pdf)** (28 pages)

## The problem

Verizon's 2024 DBIR attributes 68% of confirmed breaches to the human
element, and the security awareness training market is on track to pass
$10 billion a year by 2027. Neither number is moving the other. The reason
is that the standards mandating this training — SOC 2, ISO 27001, NIST CSF
2.0 — specify only that training occur. They say nothing about cadence,
modality, assessment, or instructional design. Compare that to how the same
standards treat technical controls, where they will specify log retention
in days and encryption at AES-256. Organizations get audit credit the moment
training is delivered, so the rational move is an annual slide deck and a
ten-question quiz. Auditors have no rubric to challenge it. Everyone passes,
and people keep clicking the links.

## What SAFE measures

Seven principles from the learning science literature, each supported by two
peer-reviewed studies, scored on a 0–4 maturity scale for a composite out of 28:

- **Active Learning** — learners solve and decide rather than watch
- **Chunking** — material sized to working-memory limits
- **Distributed Practice** — spaced across time instead of massed
- **Retrieval Practice** — recall rather than recognition
- **Anchoring** — new material tied to existing knowledge
- **Social & Collaborative** — peer discussion and shared challenges
- **Timely Feedback** — correction delivered close to the mistake

Scoring runs from 0 (no requirement) through 2 (a requirement with no
specificity) to 4 (adaptive, metrics-driven, revisited each audit cycle).

## What I found

Scoring the SAT controls in each major standard against the rubric:

| Standard | SAFE score (of 28) |
|---|---|
| SOC 2 (CC1.4, CC2.2) | 4 |
| ISO 27001:2022 (7.2, 7.3, A 6.3) | 3 |
| NIST CSF 2.0 (PR.AT) | 1 |

Every standard scores 0 on retrieval practice, anchoring, collaborative
learning, and timely feedback — four of the seven things that make training
work. Reworking a policy against the framework moves a SOC 2-compliant
program from 4 to 19 without any principle exceeding level 3, meaning most
of the gap is closeable with what teams already have.

## What the paper includes

A design matrix translating each principle into concrete controls at every
score level, a five-step implementation checklist, a scorecard template, a
sample rewritten SAT policy, and a proposed path to integrating SAFE into
SOC 2, ISO 27001, and NIST CSF as an addendum and eventually a requirement.

## Limitations

The link between SAFE scores and lower incident rates is correlational.
Well-run programs adopt many good practices at once, and prevented incidents
can't be counted. Scoring also carries auditor subjectivity, particularly
between levels 2 and 3. The paper says all of this in section 6.


---

Joshua Tjong · [LinkedIn](https://www.linkedin.com/in/joshua-tjong)
