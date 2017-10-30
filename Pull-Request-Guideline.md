### Pull Requests creation
Use Pull Requests (PRs) to share your solutions during our course.
* Create PRs from your forks to your personal branches in this repository (refer to [Branches table](https://github.com/Kernel-GL-HRK/gl-kernel-training-2017/wiki/Branches)).
* Periodically sync your personal branches with _**master**_ branch.
* Treat first message of PR discussion as PR description (you can edit it).
* Use `@mentions` to ping others if you need some reaction.

### Formatting patches
* Format your patches according to kernel coding standards.
* Commit messages should include:
  * subject line (started from [tags]);
  * descriptive body, separated by empty line;
  * [Signed-off-by line](https://stackoverflow.com/questions/1962094/what-is-the-sign-off-feature-in-git-for) (use `-s` option to git commit)
* If new exercise, you provide solution for, is based on another exercise or third-party code,
you should commit a clean copy first (don't forget to mention its origin in the commit message) and then commit patch with your changes for this exercise.
* If original code requires cleaning up (e.g. to conform code standards or to remove unneeded functionality) - do it as separate commit (prior to providing your changes).
