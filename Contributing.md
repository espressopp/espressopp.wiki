Contributing page contains rules and guideline how you can contribute to the project. It is the place where you find out that we employ pull requests strategy to provide testing and code reviewing.

First draft of instructions for first-time contributors to espressopp. This needs to be much more detailed... We can also debate how high we want to set the barrier for first-time contributors, who may never have heard of git, github, unit testing, etc.

1. Write some code you want to contribute to espressopp
2. Create an account on github
3. Do some reading to understand the concepts: fork, branch, remote, push, pull, pull request, unit test
4. On github, make your own fork of https://github.com/espressopp/espressopp (a.k.a. the developer version of espressopp)
5. On your local machine, make a local clone of https://github.com/espressopp/espressopp and/or your own fork
6. Put your new code in your local repository (local copy of the developer version), check it compiles
7. Document your new code in the .py file and write a unit test
8. Check you have commited all your changes in your local repository
9. Connect your fork to travis (https://travis-ci.org/)
10. Push to your fork
11. Wait to see if everything compiles okay on travis
12. Make a pull request from your fork to the main repository https://github.com/espressopp/espressopp
13. Wait for some other developer to review your code and possibly request some changes
14. Make the requested changes, if any
15. Wait for some other developer to accept your pull request!