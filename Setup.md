# Tools

For this project, here's a list of tools that you should use:
- [Visual Studio Code](https://code.visualstudio.com/) or [PyCharm Community Edition](https://www.jetbrains.com/pycharm/) for editing code
- [Scoop](https://scoop.sh/) for a command-line installer
- ~[pipx](https://github.com/pypa/pipx) as command-line installer to install Poetry~
- [Poetry](https://python-poetry.org/) as a dependency manager used for this project
- [Git](https://git-scm.com/) as the change management software
- [GitHub Desktop](https://github.com/apps/desktop) _Recommended_ for easier commits/interfacing with GitHub. You can use any Git GUI (or not) such as [GitExtensions](https://gitextensions.github.io/). I personally use both.

_Note: Besides Visual Studio Code or Pycharm, you should not install these manually and follow the instructions below._

# Tool Setup Instructions

1. Open a PowerShell terminal.
2. Run the following commands to install Scoop (allow whatever permissions PowerShell asks for):
```ps
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
Invoke-RestMethod -Uri https://get.scoop.sh | Invoke-Expression
```
3. Upon successful installation of Scoop, run the following commands (you may need to close and open a new instance of PowerShell):
```
scoop install main/poetry
scoop install main/git
scoop install main/poetry
scoop install extras/github
```
4. Log into GitHub. (Register if you do not have an account)
5. Let me know what your account name is so I can grant you permissions to view the repository.
6. After you have been granted permissions, open GitHub desktop. After logging in, click "Add" -> "Clone Repository". Under URL, input: `https://github.com/nightconcept/nightrunner-purgatory.git` and click "Clone".
7. Congrats, you now have a local copy to work with! All of your work should be done on a branch. I won't be teaching git basics, so you can refer to a video like this one: [Git and GitHub for Beginners - Crash Course - YouTube](https://www.youtube.com/watch?v=RGOj5yH7evk).
