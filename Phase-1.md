## Minutes from Kick-off Meeting Part 1: 

### Intros

- HT is GSoD admin
- NB is project manager, works at Cynkra
- BG part of steering committee
- BU also: writer on GSoD 2021

### Docs

- Proposal
    - https://github.com/rstats-gsod/gsod2022/wiki/GSOD-2022-Proposal
- Dev Guide: https://contributor.r-project.org/rdevguide
    - Links to issues: https://github.com/r-devel/rdevguide/issues/23
    - https://github.com/r-devel/rdevguide/issues/33

### Rachitt's Work Plan

Action items
- [ ] Scope out and create a list of areas that need to be rewritten to be beginner-friendly
- [ ] Outdated/irrelevant chapters and sections to be listed for renewal and edits.
- [ ] Reading up on R-Devel docs again and strength understanding of the codebase.
- [ ] Proposed order for new chapters:
    - [ ] Contributor and PR bot : not needed for the repo.
    - [ ] Installing R from source (beginner friendly)
    - [ ] Workflow for patches and testing patches
    - [ ] Diagram for R development workflow
    - [ ] Adding examples as case studies.
    - [ ] Add timelines to weekly

### Notes

- Adding new docs would be higher priority.
- Spend more time understanding, and than writing new documents.
- With two writers, can have one focused on editing while the others is focused on new content.
- Add dates as in a GSoC project, to track progress.
- Add labels to PR.
- Ben would setup a document for the project tracking
- Issue tracker would be needed to tried to understand scale. 
- Put meeting minutes in gsod repo: https://github.com/rstats-gsod/gsod2022/wiki/

---

##  Minutes from Kick-off Meeting Part 2:

### Intros

- NB as Project manager
- SK worked on the original version of the R dev guide, technical writer for project
- TL member of R Core
- BG member of R Foundation, has contributed to R core

### Saranjeet's Work Plan

- Addressing some of the structural issues of the guide, to make it easy to reference, easy to cite contributors, list it on the bookdown.org homepage (address some questions from Gabe and Mine from last year's meetings)
- Start writing the translations chapter
- Rework on the testing chapter/include a separate chapter
- Include case studies in the guide wherever appropriate 
- Include/Reference examples in existing chapters of the guide
- Revisit and finish reviewing chapters from where we left off last year
- Include schematic diagram in the guide (only for well established processes - to avoid maintenance load that is usually associated with the frequently evolving processes)
- Incorporate learnings from the Collaboration Campfires

### Notes

- Technical writers will work for 180 hours till mid November: about 1 day a week.
- Case studies could be examples taken from Bugzilla
- Make sure to keep sections of the guide up to date (e.g. installation) (check the installation guidelines of the latest release version of R, what version of RTools is required, include instructions about installing on various OS in addition to Windows OS)
- Make sure to be able to generate pdf & download
- Eventually try out on potential contributors
- Guidelines on contributing to the GSoD project: https://docs.google.com/document/d/1w624DWEyxt3tO-RDF8Ktlfbd7G9nFZW0_b-uZq4d2fg/edit