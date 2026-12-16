---
title: "Participate"
lede: "Participation is open and free to individuals and teams from academia and industry. Enter one task or both, in any of the language tracks."
description: "How to participate in MMCultureQA SemEval 2027: registration, data, the code repository, submission, and rules."
ctas: [register, github, slack]
priority: 0.9
changefreq: weekly
---

## How it works

<ol class="steps">
  <li>Fill in the <a href="{{ site.registration_url }}" rel="noopener" target="_blank">registration form</a> and accept the dataset usage terms.</li>
  <li>Download the tracks you want from <a href="{{ site.dataset_url }}" rel="noopener" target="_blank">Hugging Face</a>. {{ site.data.languages | where: "splits", "Train · Dev · Devtest" | size }} tracks have train, dev and devtest data; the rest follow the <a href="/#dates">timeline</a>.</li>
  <li>Build a system for Task 1 (spoken), Task 2 (textual), or both, in whichever language tracks you choose.</li>
  <li>Check your scores locally with the <a href="{{ site.github_url }}/tree/main/scorer" rel="noopener" target="_blank">scorer</a>, and validate your file with the <a href="{{ site.github_url }}/tree/main/format_checker" rel="noopener" target="_blank">format checker</a>.</li>
  <li>Upload your devtest predictions now, and your test predictions during the evaluation phase, on the <a href="#submission">submission platform for your task</a>.</li>
  <li>Submit a <a href="{{ '/submission/' | relative_url }}">system description paper</a> for the SemEval 2027 proceedings (required for every team) through <a href="https://openreview.net/group?id=aclweb.org/ACL/2027/Workshop/SemEval_Task-6" rel="noopener" target="_blank">OpenReview</a>, and present it at the workshop, co-located with ACL 2027.</li>
</ol>

## Participation tutorial

Download the [participation tutorial (PDF)]({{ '/assets/tutorials/participating-shared-task-tutorial-semeval-2027.pdf' | relative_url }}) for a guide to taking part in the shared task.

## Code

The [code repository]({{ site.github_url }}) holds everything you need to run and check a system:

<ul class="repo-links">
  <li><a href="{{ site.github_url }}/tree/main/data" rel="noopener" target="_blank"><b>data</b></a> download the tracks from Hugging Face</li>
  <li><a href="{{ site.github_url }}/tree/main/baselines" rel="noopener" target="_blank"><b>baselines</b></a> a runnable starting point</li>
  <li><a href="{{ site.github_url }}/tree/main/scorer" rel="noopener" target="_blank"><b>scorer</b></a> the official ranking metric, so you can reproduce your score</li>
  <li><a href="{{ site.github_url }}/tree/main/format_checker" rel="noopener" target="_blank"><b>format checker</b></a> validate a submission file before you upload it</li>
</ul>

## Submission

Upload your predictions through the corresponding task page:

- [Task 1: Spoken Visual QA](https://eval.qcri.org/web/challenges/challenge-page/1/overview)
- [Task 2: Textual Visual QA](https://eval.qcri.org/web/challenges/challenge-page/2/overview)

**Note:** The dev-test leaderboards are open for seventeen tracks. Leaderboards for Brazilian Portuguese, Spanish, Hausa, and Chinese (Mandarin) will follow; their train, dev and devtest data are already available on [Hugging Face]({{ site.dataset_url }}). Pick your language in the Language field when you upload. The test phase opens with the evaluation period in January.

**Data update (14 December 2026):** Geographic filtering changed the train, dev and devtest sets for affected country tracks. Re-download the latest data files and corresponding image and audio archives for those tracks before further training, evaluation, or submission. MENA and the final test sets are unaffected.

### Submission tutorial

<figure>
  <video controls playsinline preload="none" width="1910" height="1080" aria-labelledby="submission-tutorial" poster="{{ '/assets/videos/submission-tutorial.jpg' | relative_url }}">
    <source src="{{ '/assets/videos/submission-tutorial.mp4' | relative_url }}" type="video/mp4">
  </video>
  <figcaption>See how to upload predictions and view the leaderboard (1:48). <a href="{{ '/assets/videos/submission-tutorial.mp4' | relative_url }}" download>Download the MP4</a>.</figcaption>
</figure>

## Rules

These rules apply to both subtasks.

- Enter any subset. Systems are ranked per task and per track.
- The official ranking metric is BERTScore F1, described under
  [Evaluation](/tasks/#evaluation).
- **Open-weight models during inference.** Any architecture, pipeline, fine-tuning or prompting
  setup is allowed, as long as every model used during inference has publicly released weights.
  You may run these models yourself or call them through a hosted API.
- **Test-time augmentation.** You may transform images, paraphrase questions, and aggregate
  answers across variants if the transformations preserve the original meaning.
- **Unsupervised test-time adaptation.** You may update model parameters using only unlabeled
  evaluation inputs and models with publicly released weights.
- **Inference strategies.** Self-consistency, chain-of-thought reasoning, self-refinement, and
  minimum Bayes risk (MBR) decoding are permitted under the open-weight rule.
- **Public external data and retrieval.** Public external data, including the original OASIS
  dataset, is permitted. You may use online retrieval and reverse image search to retrieve public
  knowledge. Prevent evaluation data leakage in all cases and follow the open-weight rule for
  any model used during retrieval at inference.
- **Closed models.** Before inference, closed models may be used for feature extraction and data
  augmentation on training data and external knowledge resources. Evaluation inputs must be
  processed without closed models, including when features are computed in advance. The organizers
  may ask teams to share their code repository, and public release is strongly encouraged.
- **Computational resources.** There are no predefined limits on inference passes or computational
  resources per sample.
- **A system description paper is mandatory.** Every participating team must submit at least one
  after the evaluation period. Document all methods, models, and external resources used. We
  strongly encourage one paper covering both tasks. Two papers are allowed for completely
  different methodologies. Organizers may ask teams to combine papers if the approaches are
  similar. See the [system paper guidelines]({{ '/submission/' | relative_url }}), including
  the mandatory OASIS citation.
- The data is licensed for non-commercial research use. See the [dataset page](/oasis/#license).

See the [Evaluation and Data FAQ]({{ '/faq/#evaluation-and-data' | relative_url }}) for individual answers.

## Questions?

Ask in the [community Slack]({{ site.slack_url }}) or contact the [organizers](/organizers/).
