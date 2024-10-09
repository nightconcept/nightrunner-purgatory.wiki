# Tools

For this project, here's a list of tools that you should use:
- [Visual Studio Code](https://code.visualstudio.com/) for editing code with Python extension installed (the extension must be manually installed)
- [Scoop](https://scoop.sh/) for a command-line installer
- ~[pipx](https://github.com/pypa/pipx) as command-line installer to install Poetry~
- [Poetry](https://python-poetry.org/) as a dependency manager used for this project
- [Git](https://git-scm.com/) as the change management software
- [GitHub Desktop](https://github.com/apps/desktop) _Recommended_ for easier commits/interfacing with GitHub. You can use any Git GUI (or not) such as [GitExtensions](https://gitextensions.github.io/). I personally use both.
- [pyenv-win](https://pyenv-win.github.io/pyenv-win/) as a way to manage Python versions. 


_Note: Besides Visual Studio Code or Pycharm, you should not install these manually and follow the instructions below._
_Note 2: I would recommend you uninstall any and all versions of [Python](https://www.python.org/) you have downloaded unless you are already using `pyenv` as the tool to manage your version(s) of Python._

# Tool Setup Instructions

1. Open a PowerShell terminal.
2. Run the following commands to install Scoop (allow whatever permissions PowerShell asks for):
```ps
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
Invoke-RestMethod -Uri https://get.scoop.sh | Invoke-Expression
```
3. Upon successful installation of Scoop, run the following commands (you may need to close and open a new instance of PowerShell):
```
scoop install main/git
scoop install main/poetry
scoop install extras/github
scoop install main/pyenv
```
4. Log into GitHub. (Register if you do not have an account)
5. Let me know what your account name is so I can grant you permissions to view the repository.
6. After you have been granted permissions, open GitHub desktop. After logging in, click "Add" -> "Clone Repository". Under URL, input: `https://github.com/nightconcept/nightrunner-purgatory.git` and click "Clone".
7. Congrats, you now have a local copy to work with! All of your work should be done on your fork and pull requested to main when complete. See CONTRIBUTING.md (link to repo soon) for details.
8. Now you will need to set up the Python interpreter. Find the most current version used for the game in .python-version. Then in the command line, run: `pyenv install 3.11.9` replacing 3.11.9 with the possibly updated version in the .python-version file. This step is intended to give Poetry access a version of Python to manage.
9. Next, navigate to the repo directory (where README.md sits). In the command line, run `poetry install`. This creates a virtual environment with the correct version of Python to use with the game. You should see something like this:
```
poetry install
Using python3.11 (3.11.9)
Creating virtualenv nightrunner-purgatory-wOfB_M-6-py3.11 in /Users/danny/Library/Caches/pypoetry/virtualenvs
Installing dependencies from lock file

Package operations: 6 installs, 0 updates, 0 removals

  - Installing pycparser (2.22)
  - Installing cffi (1.17.1)
  - Installing numpy (2.1.2)
  - Installing typing-extensions (4.12.2)
  - Installing pygame-ce (2.5.1)
  - Installing tcod (16.2.3)
```
10. If you have any instances of VSCode open, close them. Open the game repo in VSCode and open the main.py file. In the bottom right you should see something like `3.11.9 ('nightrunner-purgatory-wOfB_M-6-py3.11': Poetry)` which indicates which virtual environment VSCode will use. If you see something else, click on it and see if there is one that includes "Poetry" in it and also has the correct Python version and select that one.
11. Try running the main.py file by clicking play at the top in VSCode. If you wish to run the game manually by command line, you must have poetry run the game for you (`poetry run python main.py`).

## Common Errors
- If you try to run main.py and get `ModuleNotFoundError: No module named 'pygame'` this is very likely because you are not in the right virtual environment. You could be running on a system environment or an incorrect virtual environment.
