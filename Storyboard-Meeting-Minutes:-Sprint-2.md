As our development really starts kicking up, I've decided to log down minutes from our standups here!

# Standup 10/25/22

## Code Updates

- Added automatic checks before PR; these checks need to pass before a PR can be merged!
- Added support for [jest,](https://jestjs.io/ "Jest homepage") a JS testing framework that we can use for unit tests.
    - Jest is automatically called as part of PR checks!
- Added rules to protect the main branch
    - You can no longer commit to main. You must create a new branch, then make a PR into main.
        - Automatic checks have to pass before PR can be merged
    - Debating whether to add requirements for code reviews, will create Slack poll about this
- Refactored devtips files into the project wiki; removed devtips files from the code.

## Project Plans

- We want to start pair programming, but this week is hard...midterms for lots of people!
    - We plan to really start pair programming on Friday, 10/28, when most of us are free.
    - In the meantime, we'll code as much as we can individually.
- **Our big focus right now is to really get our features on the ground.**
    - A good place to start: **the login system!** (Also, security is important for our project requirements.)
    - Backend will take work, but shouldn't be too awful.
    - Frontend is scary! (Especially React!) 
        - Focus on finding online React templates that we could use as a guide
            - We can adapt these later to suit our needs! 
        - Also take a look at online React tutorials (YouTube, for instance?)
        - Backup plan: Just do some basic HTML for now. Ugly, but is functional with our backend.