---
title: RMP
description: Plan how your research outputs will be made reproducible, and publish the plan with a DOI.
type: Tools
page_id: rmp
---

## What it is and when it is useful

An RMP is a plan that describes how the outputs of a research project (data, software, workflows) will be made reproducible. It is written at the start of a project and updated as the project goes on. In REWIRE, RMPs are created with [ARGOS](https://argos.openaire.eu), the OpenAIRE service for research plans.

An RMP is useful when:

- you start a project and want to decide early how others will be able to rerun your work;
- a funder or institution asks for a plan for your research outputs;
- you work in a team and want everyone to follow the same practices.

## How it works

In ARGOS you create a plan from a blueprint. Its templates ask questions about each research output, for example where it will be stored, under which licence it will be shared and which software environment it needs. Your team fills in the plan together, checks it, and publishes it with a DOI. Later you update the plan and publish a new version.

A minimal example: an excerpt from an RMP for one research output.

| Question | Answer |
|---|---|
| Research output | Analysis code for the main results |
| Where will it be stored? | In a public git repository, archived in Software Heritage at publication |
| Under which licence will it be shared? | MIT |
| How can the software environment be recreated? | With [Guix](guix): the repository contains `manifest.scm` and `channels.scm` |
| How are data and code packaged together? | As an [RO-Crate](ro-crate), deposited in Zenodo with a DOI |

## How to get started

1. **Log in to [ARGOS](https://argos.openaire.eu/login)** with your preferred account. 
2. **Click New plan** on your dashboard, or go directly to [argos.openaire.eu/plans/new](https://argos.openaire.eu/plans/new). Then pick a blueprint. A blueprint is the ready-made structure of the plan; the templates in it define the questions. If your institution has its own space in ARGOS, use its blueprint.
3. **Add your research outputs**, starting with the most important one, for example your analysis code.
4. **Answer the questions** for each output. Short, concrete answers are enough at the start.
5. **Invite your colleagues** to review and complete the plan.
6. **Publish the plan with a DOI** once it is complete, and publish a new version when your plans change, for example at project milestones.

## Further resources

- [ARGOS Service for Users](https://openplato.eu/course/view.php?id=122): a step-by-step course on using ARGOS for RMPs, from setting up your account and creating a plan to publishing it with a DOI and updating it over time
- [ARGOS Service for Admins](https://openplato.eu/course/view.php?id=150): how to design the structure and questions of plans, adapted to different research outputs and activities
- [ARGOS Tenants Admin Guide](https://openplato.eu/course/view.php?id=547): how to set up and manage a dedicated space in ARGOS as an organisation admin, starting with a test environment
