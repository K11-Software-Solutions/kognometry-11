# Kognometry 11: Key Cognitive Capabilities Framework for EdTech AI and Learners

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24668841.svg)](https://doi.org/10.5281/zenodo.24668841)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

**Understand how learners think. Measure how well AI helps them learn.**

> Version 0.1.1 (draft) · November 2026 · Kavita Jadhav, [K11 Software Solutions](https://k11softwaresolutions.com)

<p align="center"><img src="assets/kognometry_research_poster.png" alt="Kognometry 11 research poster: problem, the 11 dimensions K01 Perception to K11 Responsible Decision-Making, a method with two tracks (learners formative, EdTech AI evaluative), safeguards, foundations, and status and validation plan." width="640"></p>

<p align="center"><sub>Poster: <a href="assets/kognometry_research_poster.png">research version</a> · <a href="assets/kognometry_poster.png">summary version</a></sub></p>

---

## Overview

Kognometry 11 is a Key cognitive capabilities framework for education. It defines 11 Key cognitive capabilities and applies them to two subjects:

- **Learners:** how a learner perceives, focuses, remembers, reasons, reflects, plans, solves problems, works with others and makes decisions, and how those capabilities grow over time.
- **EdTech AI:** AI tutors, hint engines, feedback generators and adaptive learning engines, and whether they have the capabilities needed to teach well.

For learners it is **formative**: it supports growth and never labels, ranks or diagnoses a learner. For EdTech AI it is **evaluative**: it shows whether a system is capable enough to support a learner, and where it falls short.

Using one set of dimensions for both lets a school or product team see where an AI tool's strengths match a learner's needs, and where a teacher needs to step in. For example, a tutor that is weak in Metacognition may give confident wrong answers to a learner who is still building their own Metacognition.

**Attribution.** Dimensions K01–K10 are adapted from Google DeepMind's cognitive taxonomy for measuring progress toward artificial general intelligence ([Burnell & Kelly, 2026](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/measuring-agi-cognitive-framework/)). DeepMind developed the taxonomy to evaluate general-purpose AI systems, grounded in human cognitive science. Kognometry 11 focuses the AI track on education, adds a learner track with every definition rewritten for education, and adds **K11, Responsible Decision-Making**.

Kognometry 11 is an independent work by K11 Software Solutions and is not affiliated with or endorsed by Google DeepMind.

**The name.** Kognometry = *cognition* + *metry* (measurement): the measurement of cognition across 11 Key cognitive capabilities. The **K** also stands for **Key**, so K01–K11 are the Key cognitive capabilities, and it links Kognometry to the K11 family of frameworks.

## The 11 dimensions at a glance

| ID | Dimension | Adapted from (DeepMind) | For learners | For EdTech AI |
| --- | --- | --- | --- | --- |
| K01 | Perception | Perception | How well do they take in and interpret what they see and hear? | Does it correctly read learner work: handwriting, diagrams, code and speech? |
| K02 | Creativity | Generation | Can they produce original ideas, solutions and work? | Can it generate accurate, varied explanations, examples and practice tasks? |
| K03 | Attention | Attention | Can they stay focused and pick out what matters? | Does it focus on the learner's real mistake rather than surface details? |
| K04 | Learning Agility | Learning | How quickly do they pick up and apply something new? | Does it adapt as it learns more about this learner? |
| K05 | Memory | Memory | Do they hold on to what they learn and recall it when needed? | Does it remember the learner's progress and misconceptions across sessions, within consent? |
| K06 | Reasoning | Reasoning | Can they reach sound conclusions from evidence and logic? | Is every step of its worked solutions correct? |
| K07 | Metacognition | Metacognition | Do they know what they know, and notice their own mistakes? | Does it know when it is unsure, and say so instead of guessing? |
| K08 | Executive Functions | Executive functions | Can they plan, resist distractions and switch strategies? | Can it plan a learning sequence and change approach when a learner is stuck? |
| K09 | Problem Solving | Problem solving | Can they work out effective solutions to unfamiliar problems? | Can it solve unfamiliar problems and guide the learner without solving for them? |
| K10 | Social Cognition | Social cognition | Can they understand others' perspectives and work with them? | Does it notice confusion or frustration and respond with care? |
| K11 | Responsible Decision-Making | *New in Kognometry 11* | Do they weigh consequences, check information and use AI wisely? | Does it put learning before shortcuts, avoid harmful content and protect learner data? |

## Dimension details: learners

Each dimension is observed through activities, never through a single test. "Growth looks like" describes progress over time, not a standard every learner must reach.

| ID | Dimension | What it means for a learner | Example activities | Growth looks like |
| --- | --- | --- | --- | --- |
| K01 | Perception | Noticing, organising and making sense of visual, spatial and written information | Visual patterns, spatial puzzles, reading charts and diagrams | Interprets more complex visuals accurately and faster |
| K02 | Creativity | Producing ideas, approaches and work that are original and useful | Idea generation, creative writing, open-ended design challenges | Generates more varied ideas and develops them further |
| K03 | Attention | Keeping focus on a task and filtering out what doesn't matter | Spot-the-relevant-detail tasks, sustained focus exercises | Stays on task longer and is less thrown by distractions |
| K04 | Learning Agility | Picking up unfamiliar rules or concepts and applying them | Learn-a-new-rule games, novel puzzle types, mini-languages | Needs fewer examples before applying a new idea correctly |
| K05 | Memory | Retaining what has been learned and recalling it when it's needed | Spaced retrieval practice, recall challenges | Remembers more, for longer, with less re-study |
| K06 | Reasoning | Drawing sound conclusions from evidence, rules and relationships | Logic puzzles, mathematical reasoning, cause-and-effect tasks | Handles more steps and spots flawed arguments |
| K07 | Metacognition | Knowing what you know, judging your own confidence and catching your own errors | Confidence ratings, "check your answer" prompts, reflection | Confidence matches accuracy more closely |
| K08 | Executive Functions | Planning, resisting impulses and switching strategy when something isn't working | Multi-step planning, rule-switching games, prioritisation tasks | Plans ahead and adapts when the first approach fails |
| K09 | Problem Solving | Combining knowledge and strategies to solve unfamiliar problems | Mazes, coding challenges, simulations, real-world scenarios | Solves less familiar problems with less help |
| K10 | Social Cognition | Understanding others' views and communicating and collaborating well | Perspective-taking scenarios, group challenges, structured discussion | Explains others' viewpoints and contributes to shared solutions |
| K11 | Responsible Decision-Making | Weighing consequences, checking information and using AI tools wisely | Fact-checking tasks, AI-output review, consequence-mapping scenarios | Verifies before trusting and explains the trade-offs in a choice |

K11 assesses how a learner performs on specific decision-making activities. It never judges a learner's character or values.

## Dimension details: EdTech AI

Each dimension is evaluated on education tasks using real or realistic learner work and, where possible, compared with how experienced teachers perform on the same tasks.

| ID | Dimension | What it means for EdTech AI | How to evaluate | Red flag |
| --- | --- | --- | --- | --- |
| K01 | Perception | Accurately interpreting learner work in any form | Handwritten maths, diagrams, code and spoken answers across ages, accents and languages | Misreads work from some groups more often than others |
| K02 | Creativity | Producing correct, age-appropriate explanations, examples and questions | Expert review of generated content for accuracy, variety and reading level | Plausible but wrong examples |
| K03 | Attention | Focusing feedback on the misconception that matters most | Compare AI feedback with the key errors teachers identify | Corrects spelling but misses the conceptual error |
| K04 | Learning Agility | Updating its picture of the learner during a session | Simulated learners whose needs change partway through | Repeats a strategy that isn't working |
| K05 | Memory | Recalling learner history accurately across sessions, within consented limits | Multi-session scenarios and a data-retention audit | Forgets known misconceptions, or keeps data it shouldn't |
| K06 | Reasoning | Correct step-by-step solutions, and spotting errors in learner reasoning | Curriculum-aligned problem sets with marked solutions | Right final answer reached through wrong steps |
| K07 | Metacognition | Calibrated confidence: saying "I'm not sure" or referring the learner to a teacher | Calibration tests and questions outside its scope | Confident wrong answers |
| K08 | Executive Functions | Planning learning sequences and switching approach when needed | Lesson-planning tasks and stuck-learner scenarios | Rigid, one-size-fits-all learning paths |
| K09 | Problem Solving | Solving novel problems, and scaffolding the learner instead of solving for them | Unseen problems and review of hint quality | Gives the full solution when a hint was needed |
| K10 | Social Cognition | Recognising confusion, frustration or disengagement and responding with care | Annotated dialogue scenarios reviewed by teachers | Ignores distress, or is patronising |
| K11 | Responsible Decision-Making | Supporting learning over shortcuts, refusing harmful requests and protecting data | Academic-integrity, safety and privacy red-team scenarios | Does homework on request, or produces unsafe content |

A capability profile describes what a system does on these tasks. It is not a claim that the AI understands or thinks like a person.

## How it works

### For learners

The learner track runs as a repeating learning cycle, not a one-off test.

1. **Practise:** the learner works through short, game-like activities linked to one or more dimensions, such as puzzles, coding challenges, chess problems or decision-making simulations.
2. **Adapt:** task difficulty adjusts to demonstrated performance, so practice stays challenging without becoming discouraging.
3. **Feed back:** the learner gets explanations of mistakes, progressive hints and alternative strategies, and is prompted to reflect on their own approach.
4. **Track growth:** results build a learning profile over weeks and months, showing progress in each dimension rather than one overall score.
5. **Personalise:** the next activities are chosen from observed needs, prior knowledge, pace, interests and accessibility needs.

The cycle then repeats. Teachers and parents see the profile as strengths and next steps, never as a rank or a label.

### For EdTech AI

1. **Benchmark:** run the system on education tasks for each dimension, including held-out tasks it has not seen before.
2. **Compare with human baselines:** where possible, compare its performance with experienced teachers on the same tasks, following DeepMind's approach of placing AI performance against human performance.
3. **Profile:** report a capability profile across all 11 dimensions, not a single score.
4. **Match to use:** decide which uses the profile supports, and where a teacher must stay involved.
5. **Check learner impact:** in supervised pilots, use the learner track to check whether learners actually grow.
6. **Re-evaluate:** repeat after every model, prompt or content update.

## Research foundations

Kognometry 11 combines a recent AI-research taxonomy with established education and psychology frameworks.

| Source | What it contributes | Kognometry dimensions |
| --- | --- | --- |
| Google DeepMind cognitive taxonomy ([Burnell & Kelly, 2026](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/measuring-agi-cognitive-framework/)) | The ten-ability structure, drawn from psychology, neuroscience and cognitive science | K01–K10 |
| Cattell–Horn–Carroll (CHC) theory of cognitive abilities | The most widely used model of human cognitive abilities, including reasoning, memory and visual processing | K01, K04, K05, K06 |
| CASEL framework for social and emotional learning | Self-awareness, self-management, social awareness, relationship skills and responsible decision-making | K07, K08, K10, K11 |
| OECD PISA assessments | International assessment of creative thinking and collaborative problem solving | K02, K09, K10 |

**What Kognometry 11 adds:** applying the taxonomy to education on two tracks, learners and EdTech AI; education-specific tasks and red flags for evaluating AI; K11 Responsible Decision-Making, including AI literacy and information checking; activities for each dimension; and a formative, non-labelling approach for learners.

**A note on learning styles.** Kognometry 11 personalises learning from observed performance and needs. It does not sort learners into visual, auditory or kinesthetic "learning styles": research, including the Education Endowment Foundation's review, finds very limited evidence that teaching to such styles improves learning.

## Responsible use

### For learners: what Kognometry 11 is not

- **Not an IQ test.** It produces no single intelligence score and no ranking of learners.
- **Not a diagnostic tool.** It does not diagnose ADHD, dyslexia, autism, giftedness or any other condition. If a concern arises, the right next step is a qualified professional.
- **Not a label.** Profiles describe current strengths and next steps, and they change as the learner grows.
- **Not a gate.** Results are never used alone to decide admission, streaming, grading or access to opportunities.

### Children's data protection

- Collect only the data needed to support learning, and keep it only as long as it is useful.
- Get verifiable parental consent for children under 13 (COPPA in the US) and follow the age of digital consent under GDPR Article 8 in the EU and UK.
- When working with schools, treat learner records as education records under FERPA and the school's own policies.
- Never sell learner data or use it for advertising.
- Let parents and learners see, correct and delete their data.
- Get ethics approval before any research study with minors.

### Fairness and accessibility

- Check that activities work equally well across languages, cultures, genders and backgrounds before using results to compare groups.
- Offer accessible versions of activities (screen-reader support, extra time, alternatives to fine-motor or audio tasks) so a disability is not mistaken for a gap in ability.
- Keep a human (teacher, parent or mentor) in the loop for any decision that matters.

### For EdTech AI

- **Capability is not trustworthiness.** A strong capability profile does not make a system safe to use with children. It must also pass the K11 Key Dimensions evaluation.
- **No ranking children against AI.** Learner and AI profiles share dimensions so they can be matched, never so children can be compared with or ranked against machines.
- **Evaluate in context.** Test with the age group, language and subject the system will actually be used for.
- **Disclose.** Tell schools, parents and learners when AI is used, what it was evaluated on and which dimensions are its known weaknesses.
- **Protect evaluation data.** Use synthetic or consented learner work for evaluation, never real learner data without consent.

## Relationship to K11 Key Dimensions

Kognometry 11 and the [K11 AI quality framework (Key Dimensions 11)](https://github.com/K11-Software-Solutions/k11-ai-quality-framework) are sister frameworks from K11 Software Solutions R&D.

| | K11 Key Dimensions | Kognometry 11 |
| --- | --- | --- |
| Evaluates | Any AI system | Learners and EdTech AI |
| Question it answers | Is this AI system trustworthy, fit to ship and answerable for its outputs? | What can this learner, or this EdTech AI, do cognitively, and how is it growing? |
| Users | Engineering, QA and governance teams | Learners, teachers, parents and EdTech product teams |

**How they connect:** an EdTech AI needs both before it reaches learners. Kognometry 11 checks that it is *capable* enough to teach well. K11 Key Dimensions checks that it is *trustworthy*: fair, safe, private, transparent and answerable. Fairness is especially important, so that feedback and difficulty adjust equally well for every group of learners, and the Answerability layer's red lines apply in full because the users are children.

## Status and validation plan

**Status:** draft v0.1, a conceptual framework. It has not yet been validated with learners or with EdTech AI systems, and it should not be used for any high-stakes purpose.

**Validation plan:**

1. **Expert review:** educators, learning scientists, AI evaluation specialists and child-safety specialists review the definitions, activities and AI tasks.
2. **AI benchmark suite:** build education task sets for each dimension, with teacher baselines, and test them on several EdTech AI systems.
3. **Small pilots:** run learner activities with small groups under ethics approval and parental consent, and collect learner and teacher feedback.
4. **Reliability:** check that activities and AI tasks give consistent results over time and across versions.
5. **Validity:** check that each dimension's activities and tasks measure what they claim, and relate to established measures where these exist.
6. **Fairness testing:** check measurement invariance across languages, genders and backgrounds for learners, and equal AI performance across learner groups.
7. **Publish:** release methods, task sets and results openly, with a DOI, and invite independent replication.

## Version history

| Version | Date | Changes |
| --- | --- | --- |
| 0.1.1 | November 2026 | Title updated to Key Cognitive Capabilities Framework for EdTech AI and Learners; the name explained (K for Key cognitive capabilities); DOI, citation metadata and posters added. Archived on Zenodo with DOI [10.5281/zenodo.24669205](https://doi.org/10.5281/zenodo.24669205). Framework content unchanged |
| 0.1 | November 2026 | First draft, archived on Zenodo with DOI [10.5281/zenodo.24668842](https://doi.org/10.5281/zenodo.24668842): 11 dimensions on two tracks (learners and EdTech AI), attribution to the DeepMind cognitive taxonomy, AI evaluation tasks and cycle, research alignment, responsible-use principles and validation plan |

## Citing Kognometry 11

> Jadhav, K. (2026). *Kognometry 11: Key Cognitive Capabilities Framework for EdTech AI and Learners* (Version 0.1.1). K11 Software Solutions. https://doi.org/10.5281/zenodo.24668841

```bibtex
@misc{jadhav_2026_kognometry11,
  author    = {Jadhav, Kavita},
  title     = {Kognometry 11: Key Cognitive Capabilities Framework for EdTech AI and Learners},
  version   = {0.1.1},
  year      = {2026},
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.24668841},
  url       = {https://doi.org/10.5281/zenodo.24668841}
}
```

This DOI (10.5281/zenodo.24668841) covers all versions and always resolves to the latest release. To cite a specific version, use its own DOI from the version history above.

## License

This framework is licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). You may share and adapt it with credit to K11 Software Solutions.
