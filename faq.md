---
title: "Frequently Asked Questions"
layout: default
permalink: /faq/
lede: "Common questions about participation, evaluation, system papers, publication, and conference registration for MMCultureQA at SemEval-2027."
description: "Frequently asked questions about the MMCultureQA SemEval-2027 shared task: participation, data, system papers, publication fees, proceedings, and workshop registration."
---

<nav class="faq-jump" aria-label="FAQ sections">
  <a href="#participation">Participation</a>
  <a href="#evaluation-and-data">Evaluation and Data</a>
  <a href="#paper-requirements">Paper Requirements</a>
  <a href="#review-and-publication">Review and Publication</a>
  <a href="#support">Support</a>
</nav>

<section class="faq-section" id="participation" markdown="1">
## Participation

<details class="faq-item" open markdown="1">
<summary>Who can participate in MMCultureQA at SemEval-2027?</summary>

Anyone can participate, either independently or as part of a team.
</details>

<details class="faq-item" markdown="1">
<summary>Can a team consist of one person?</summary>

Yes. A single person can register and participate as a team.
</details>

<details class="faq-item" markdown="1">
<summary>How should I choose a team name?</summary>

We recommend a short, fictional, one-word team name, such as `Atlas`. Avoid using an author's name as the team name. Use the same team name for registration, leaderboard submissions, and the system description paper.
</details>

<details class="faq-item" markdown="1">
<summary>Is there a fee to participate?</summary>

Participation in the shared task is completely free.
</details>

<details class="faq-item" id="certificates" open markdown="1">
<summary>Will top-ranked teams receive certificates?</summary>

Yes. We will award certificates to the **top three teams in each subtask**: Task 1 (Spoken Visual QA) and Task 2 (Textual Visual QA).
</details>

<details class="faq-item" markdown="1">
<summary>How can I sign up?</summary>

Fill in the [team registration form]({{ site.registration_url }}), download the data from the [Hugging Face dataset]({{ site.dataset_url }}), and join our [community Slack]({{ site.slack_url }}) for announcements and updates. See the [participation page]({{ '/participate/' | relative_url }}) for the submission workflow.
</details>

<details class="faq-item" markdown="1">
<summary>Can I participate in both MMCultureQA tasks?</summary>

Yes. Teams may participate in Task 1 (Spoken Visual QA), Task 2 (Textual Visual QA), or both, in any subset of the available language tracks. See the [task definitions]({{ '/tasks/' | relative_url }}) for details.
</details>

<details class="faq-item" markdown="1">
<summary>Can I participate in multiple teams for the same task?</summary>

This depends on the task policy. If this is relevant to your team, contact the organizers before submitting runs.
</details>

</section>

<section class="faq-section" id="evaluation-and-data" aria-labelledby="evaluation-and-data-heading" markdown="1">
## Evaluation and Data {#evaluation-and-data-heading}

<details class="faq-item" markdown="1">
<summary>What does the evaluation period mean?</summary>

The evaluation period is the official competition window. Organizers release evaluation data at the beginning of this period, and system outputs are due before the deadline.
</details>

<details class="faq-item" id="submission-limits" markdown="1">
<summary>How many runs can a team submit?</summary>

Submission limits are task-specific. Check the task page and platform instructions for the final limits.
</details>

<details class="faq-item" markdown="1">
<summary>Where can I find the datasets?</summary>

The data is available from the [MMCultureQA dataset on Hugging Face]({{ site.dataset_url }}). See the [dataset page]({{ '/oasis/' | relative_url }}) and official announcements for release details.
</details>

<details class="faq-item" markdown="1">
<summary>Which models and methods can I use?</summary>

You may use open-weight models in any configuration, including zero-shot prompting, fine-tuning, retrieval, ensembles, and pipelines with several models. Every model used during inference must have publicly released weights. Document all methods, models, and external resources used in your system description paper. See the [participation rules]({{ '/participate/#rules' | relative_url }}).
</details>

<details class="faq-item" markdown="1">
<summary>Can I use an API instead of running the model myself?</summary>

Yes. Any model called through an API during inference must have publicly released weights. Closed-model APIs may be used for the purposes described below.
</details>

<details class="faq-item" markdown="1">
<summary>Can I use closed models such as GPT, Gemini or Claude?</summary>

Before inference, you may use closed models for feature extraction and data augmentation on training data and external knowledge resources. Evaluation inputs must be processed without closed models, including when features are computed in advance. Describe this use in your system description paper. The organizers may ask teams to share their code repository, and public release is strongly encouraged.
</details>

<details class="faq-item" markdown="1">
<summary>Can I use test-time augmentation and aggregate the answers?</summary>

Yes. Image transformations and question paraphrases must preserve the original meaning, and all inference models must have publicly released weights.
</details>

<details class="faq-item" markdown="1">
<summary>Can I update model parameters using unlabeled evaluation inputs?</summary>

Yes. Unsupervised test-time adaptation must use only unlabeled evaluation inputs and models with publicly released weights.
</details>

<details class="faq-item" markdown="1">
<summary>Can I use self-consistency, chain-of-thought, self-refinement, or MBR decoding?</summary>

Yes. All of these strategies are permitted when every model used during inference has publicly released weights.
</details>

<details class="faq-item" markdown="1">
<summary>Can I use online retrieval or reverse image search?</summary>

Yes. Retrieve only publicly available knowledge, prevent evaluation data leakage, and use only models with publicly released weights during inference.
</details>

<details class="faq-item" markdown="1">
<summary>Can I use the original OASIS dataset as an external knowledge source?</summary>

Yes, provided you prevent evaluation data leakage.
</details>

<details class="faq-item" markdown="1">
<summary>Are there limits on inference passes or compute per sample?</summary>

There are no predefined limits on inference passes or computational resources per sample. The platform applies [separate limits to submitted runs](#submission-limits).
</details>
</section>

<section class="faq-section" id="paper-requirements" markdown="1">
## Paper Requirements

<details class="faq-item" open markdown="1">
<summary>Do I have to submit a system description paper?</summary>

Yes. Every participating team must submit a system description paper after the evaluation period. Acceptance is subject to peer review and compliance with the SemEval submission guidelines. See the [system paper guidelines]({{ '/submission/' | relative_url }}).
</details>

<details class="faq-item" markdown="1">
<summary>Should I submit one paper or two if I participate in both tasks?</summary>

We strongly encourage teams to submit one system description paper covering both Task 1 (Spoken Visual QA) and Task 2 (Textual Visual QA). Two papers may be submitted if the methodologies are completely different. The organizers will review the papers and may ask teams to combine them if the approaches are not sufficiently different.
</details>

<details class="faq-item" markdown="1">
<summary>Where do I submit my system description paper?</summary>

Submit through the [MMCultureQA OpenReview venue](https://openreview.net/group?id=aclweb.org/ACL/2027/Workshop/SemEval_Task-6) when paper submission opens. EvalAI is for prediction files. See the [paper submission instructions]({{ '/submission/#paper-submission' | relative_url }}) for details; the exact paper deadline is TBA.
</details>

<details class="faq-item" markdown="1">
<summary>What is the paper format?</summary>

Use the ACL style template. Papers may have up to **4 pages of main content**, plus unlimited pages for references and appendices. See the [system paper guidelines]({{ '/submission/#format-and-review' | relative_url }}).
</details>

<details class="faq-item" markdown="1">
<summary>Should I anonymize my paper?</summary>

No. Review is **single-blind**. Include all authors' names and affiliations in the submitted paper.
</details>

<details class="faq-item" markdown="1">
<summary>How should the paper title be formatted?</summary>

Use this format:

`<Team Name> at SemEval-2027 Task 6: <Your Contribution>`

Example:

`Atlas at SemEval-2027 Task 6: Culturally Grounded Visual Question Answering`

Follow any additional title requirements in the official SemEval-2027 submission guidelines.
</details>

<details class="faq-item" markdown="1">
<summary>Which task and dataset papers must I cite?</summary>

Citation of the **OASIS paper is mandatory** for every system description paper. Teams must also cite the MMCultureQA task overview and SemEval shared-task dataset papers; their official titles, authors, and BibTeX entries are **TBA**. Their entries will be added to the [repository bibliography](https://github.com/mmcultureqa-semeval27/mmcultureqa/blob/main/bibtex/bibliography.bib) when available. See the [required citations and associated papers]({{ '/submission/#required-citations' | relative_url }}).
</details>

<details class="faq-item" markdown="1">
<summary>What happens if I exceed the page limit?</summary>

Submissions that exceed length requirements may be desk rejected.
</details>
</section>

<section class="faq-section" id="review-and-publication" markdown="1">
## Review and Publication

<details class="faq-item" markdown="1">
<summary>Where will accepted system description papers be published, and will they be indexed?</summary>

Accepted system description papers will be published in the official SemEval-2027 proceedings through the ACL Anthology. Previous SemEval proceedings have been indexed in Scopus, but we cannot guarantee indexing for 2027 at this stage.
</details>

<details class="faq-item" markdown="1">
<summary>Are there fees for submitting or publishing a system description paper?</summary>

There are no fees for submitting or publishing system description papers.
</details>

<details class="faq-item" markdown="1">
<summary>Where will SemEval-2027 take place?</summary>

SemEval-2027 will be co-located with ACL 2027 in Kyoto, Japan. See the [official SemEval-2027 announcement](https://semeval.github.io/SemEval2027/).
</details>

<details class="faq-item" markdown="1">
<summary>Is conference registration required for publication or presentation?</summary>

Registration is not required for publication. However, at least one author must register if the paper is to be presented at the workshop.
</details>
</section>

<section class="faq-section" id="support" markdown="1">
## Support

<details class="faq-item" markdown="1">
<summary>What if my research raises ethical concerns?</summary>

Discuss ethical considerations, including potential misuse, clearly in the system paper.
</details>

<details class="faq-item" markdown="1">
<summary>Should I release my code?</summary>

Code and data release is highly encouraged. Include the URL in the system paper when possible to support reproducibility.
</details>

<details class="faq-item" open markdown="1">
<summary>My question is not answered here. Who should I contact?</summary>

Ask in the [community Slack]({{ site.slack_url }}) or contact the [MMCultureQA organizers]({{ '/organizers/' | relative_url }}). Check official SemEval-2027 and ACL 2027 announcements for workshop and conference logistics.
</details>
</section>
