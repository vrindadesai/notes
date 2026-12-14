# Ticket Workflow
* Run the command to create a new branch:
`git switch -c pr-ad47862-BATCH-<number>`
* Make your edits and changes
* Run the following sequence of commands:
    - `yarn format`
    - `yarn lint`
    - `yarn test` -> note, you may need to run `nvm use 20` to provide all features for testing
    - `git add <relevant-files>`
* Your commit message should have the following format: `<fix/feat>: <short description> (<BATCH-number>)`
    - `git commit -m ""`
    - `git push`
* After you push, go to the Github Pull Requests tool (under the Octocat logo on the sidebar). Click the + icon and put in your description for your PR. When you create, make sure click Create Draft.