**Note**: To merge your feature branch into main, you will need **at least 2 approvals** from other team members!

### Ready to merge?
If your feature branch is in a state where you think it's ready to merge, feel free to create a **pull request** targetting **main**

Before your PR, make sure to have considered the following:
* Must have relevant **unit/UI tests** associated with the code change
* Make sure there are **no commented out blocks/lines** of code
* Make sure there are **no print statements** to the console
* Make sure you've added relevant comments
* **Run all the tests** in the project to make sure you haven't broken anything (don't just run your own tests)
* Make sure the project **compiles**

### Pull request contents
* Have a descriptive **title** specific to your change (don't just title it: Ticket #5)
* **Comment** any high-level design decisions and/or complicated parts of your code to help reviewers (this is **not** the same as code comments)
* **Avoid big pull requests**! It is much easier to review small, concentrated PRs, rather than large PRs that implement your whole feature/ticket in one go.
* If your code change includes a UI element, include screenshots!
* Add a line in the PR description like so: `Closes #<issue_number_here>`, this links your PR to the issue on the board!

After **merging**, make sure to **delete** your feature branch (Github gives you the option) to limit the number of active branches in the project.

### Reviewing pull requests
When **reviewing** pull requests, here are things to keep in mind:
* If the code is in a "**mergeable**" state, **approve** the pull request
* If the code has a **bug** or something **clearly wrong**, use the **request changes** feature to highlight what needs fixing. This also prevents the PR owner from merging until this is resolved.
* If the code has **minor styling** issues, but the rest of the code looks good, still **approve** the pull request but be sure to leave a meaningful comment. The PR owner can then have a follow-up PR addressing any minor styling issues to clean up, so they don't lose existing approvals.

### Things to note
* Pull request feedback is **not** personal, the team just wants the best version of code to be merged
* If someone takes the time to review/comment on your PR, you should **at least** address their comments/concerns before merging. Try not to merge with outstanding comments/tasks on your PR.
* If you update your PR with a new commit, any existing approvals you had will be gone.
* If something is **wrong** with the new code, and it is missed in the review process, it is the PR **owner's** responsibility, not the fault of the reviewers.
