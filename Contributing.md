Contributing page contains rules and guideline how you can contribute to the project. It is the place where you find out that we employ pull requests strategy to provide testing and code reviewing.

First draft of instructions for first-time contributors to espressopp. This needs to be much more detailed... We can also debate how high we want to set the barrier for first-time contributors, who may never have heard of git, github, unit testing, etc.

1. Create an account on github
2. Do some reading to understand the concepts: [GitHub Flow](https://guides.github.com/introduction/flow/) (with pull, push, branch, pull request) and [forking](https://guides.github.com/activities/forking/)
3. On github, make your own fork of https://github.com/espressopp/espressopp (a.k.a. the developer version of ESPResSo++). The forked project will appear in your account.
4. On your local machine, make a `clone` of your own fork. Thereby you create "local repository".
5. Modify/add some code in your local repository, check it compiles (usually the longest step)
6. Document your new code in the corresponding .py file 
7. Write a unit test (to be added to `testsuite/`) 
8. Check you have commited all your changes in your local repository
9. Connect your fork to [travis](https://travis-ci.org/)
10. `push` to your fork
11. Wait to see if everything compiles okay on travis
12. On github, make a `pull request` from your fork to the main repository https://github.com/espressopp/espressopp
13. Wait for some other developer to review your code and possibly request some changes
14. Make the requested changes, if any
15. Wait for some other developer to accept your pull request!