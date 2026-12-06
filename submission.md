---
title: "System Description Papers"
lede: "Writing and submission guidance for MMCultureQA, SemEval-2027 Task 6. The workshop will be co-located with ACL 2027 in Kyoto, Japan."
description: "MMCultureQA system paper guidelines: team names, paper policy, OpenReview submission, required citations, and BibTeX."
permalink: /submission/
openreview_url: "https://openreview.net/group?id=aclweb.org/ACL/2027/Workshop/SemEval_Task-6"
priority: 0.9
changefreq: weekly
---

<p class="buttons">
  <a class="btn" href="{{ page.openreview_url }}" rel="noopener" target="_blank">OpenReview venue</a>
  <a class="btn secondary" href="#required-citations">Required citations</a>
</p>

| Item | Guidance |
| --- | --- |
| Paper submission | [MMCultureQA on OpenReview]({{ page.openreview_url }}) |
| Paper deadline | February 2027 (tentative); exact deadline **TBA** |
| Page limit | Up to **4 pages of main content**, plus unlimited pages for references and appendices |
| Review | **Single-blind**; include all authors' names and affiliations in the submitted paper |
| Format | ACL style template and the final SemEval-2027 instructions |
| Publication | Accepted papers will appear in the official SemEval-2027 proceedings through the ACL Anthology |

Prediction files go to [EvalAI]({{ '/participate/#submission' | relative_url }}). System description papers go to OpenReview.

## Paper policy

Every participating team must submit a system description paper after the evaluation period.

We strongly encourage teams to submit one system description paper covering both Task 1 (Spoken Visual QA) and Task 2 (Textual Visual QA). Two papers may be submitted if the methodologies are completely different. The organizers will review the papers and may ask teams to combine them if the approaches are not sufficiently different.

## Team names and paper titles

A team may consist of a single person. We recommend a short, fictional, one-word name, such as `Atlas`, and recommend avoiding an author's name. Use the same team name in registration, leaderboard submissions, and the paper.

Use this title format:

`<Team Name> at SemEval-2027 Task 6: <Your Contribution>`

For example:

`Atlas at SemEval-2027 Task 6: Culturally Grounded Visual Question Answering`

## Recommended paper content

Explain the system so that readers can reproduce it and understand its results. A useful outline is:

1. **Abstract and introduction:** summarize the approach and findings, identifying the tasks and languages entered.
2. **Data and resources:** describe the training data, preprocessing, and external resources.
3. **System:** explain model choices, components, and differences between submitted runs.
4. **Experiments:** give model versions, prompts, training settings, and evaluation details.
5. **Results and analysis:** report official scores, distinguish later experiments, and discuss ablations and errors.
6. **Conclusion:** discuss limitations and lessons learned.

Describe any closed-model use for feature extraction or data augmentation before inference, following the [participation rules]({{ '/participate/#rules' | relative_url }}). Include enough detail for reproducibility. The organizers may request the code repository, and public code release is strongly encouraged.

## Format and review

Use the [ACL style template](https://github.com/acl-org/acl-style-files) and follow the final [SemEval-2027 instructions](https://semeval.github.io/SemEval2027/).

- **Length:** up to **4 pages of main content**, plus unlimited pages for references and appendices.
- **Review:** **single-blind**. Include all authors' names and affiliations in the submitted paper.

Acceptance is subject to peer review and compliance with the submission guidelines. Before uploading, check the page count, author information, title, required citations, resource disclosures, and PDF rendering.

## Paper submission

Submit your paper through the [MMCultureQA OpenReview venue]({{ page.openreview_url }}) when submission opens. The exact deadline is **TBA**; February 2027 is tentative.

SemEval-2027 will be co-located with ACL 2027 in Kyoto, Japan, as announced on the [official SemEval website](https://semeval.github.io/SemEval2027/).

## Required citations

Every system description paper must cite:

1. **The MMCultureQA task overview paper — TBA.**
2. **The SemEval shared-task dataset paper — TBA.**
3. **The OASIS paper — mandatory.** Its BibTeX is provided below.

The official titles, author lists, and BibTeX entries for the overview and SemEval dataset papers are **TBA**. Their entries will be added to the [repository bibliography](https://github.com/mmcultureqa-semeval27/mmcultureqa/blob/main/bibtex/bibliography.bib) when available.

### Associated papers and BibTeX

Citation of **OASIS** is mandatory. Cite the other two associated papers when relevant to your methods or analysis.

The latest BibTeX entries are maintained in the [repository bibliography](https://github.com/mmcultureqa-semeval27/mmcultureqa/blob/main/bibtex/bibliography.bib). The overview paper's BibTeX will be added to that file when available.

```bibtex
{% include_relative assets/bib/associated-papers.bib %}
```
