# Catch-up 2022-10-12

## Lluís 

- Linux PR
   - Anything left? Heather to look ASAP.

- Windows installation
   - Put instructions for installing Subversion earlier, with MikTeX etc
   - What to put for RTools as version number changes? Try to make generic to allow for new versions, always to point to the latest version
   - Couldn’t get to work with MiKTeX (couldn't find on path) - will try again. Could get to work with full installation of TeXLive.
   - For MikTeX might need to set so that it installs packages on the fly.
- Need to build vignettes and manuals to pass checks (this applies to all OS). Lluís will check.
- Also check how R is built for Windows on r-svn repo, see it passes check there.

- Coding/formatting issues
   - How to solve issue of initial space appearing in code block?

     For the code cells, Saranjeet has been using 
        ~~~
        ```{r, eval = FALSE}
        code_here
        ```
        ~~~
     Instead of:
        ~~~
        ```
        code_here
        ```
        ~~~
     Maybe
        ~~~
        ```sh
        code_here
        ```
        ~~~
    works better? But perhaps Saranjeet's way makes the "copy code" link show up - Lluís will investigate.
    Perhaps we can have `eval = FALSE` as a global option.
 - Might be a good idea to fold long code blocks or put in tab.

 - Next: 
    - Mac OS installation instructions
    - GitHub workflow: will try with real documentation patch.

## Saranjeet

- Intro chapter
   - Intro to Bugzilla. Based on Bug BBQ README and video. Got 404 on slides. Heather will find slide source code and perhaps fix link.
   - Intro to include: intro to Bugzilla, step-by-step guide to contributing, how to contribute to guide.
   - Ready for review by next week

- Next steps: 
    - Better to work on testing chapter next, so there is time to collect feedback before end of GSoD official coding period.
    - Then address comments on other chapters.
    - Plans to help with case study - needs to be written between Nov 15 and Nov 30.

- Approach to merging/addressing issues
    - Quick fixes can be addressed straight away (typos, minor edits).
    - Ideally also fix issues that correct existing content vs add new content.
    - Also aim to fix issues that can be reviewed quick (e.g. by person that suggested change).
    - Issues that need review by multiple, or are likely to generate a lot of discussion, can be separated into new issues, so that we can at least merge an improved chapter (ideally before writing case study).

## Next week

- Saranjeet will drop a note to Nicolas to schedule for next week.
 