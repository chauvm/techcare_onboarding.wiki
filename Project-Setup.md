Common tools to start a repo:
- cookiecutter: project template https://github.com/cookiecutter/cookiecutter
- precommit: run lint and other santity tests for git commits https://pre-commit.com/
- language specific environment management: For Python, use venv to create a repo's Python environment and define Python dependencies in requirements.txt. Avoid running `pip install <library>` directly on your system.
- .gitignore: Use sites such as https://www.toptal.com/developers/gitignore to generate `.gitignore` file to avoid accidentally committing system files or sensitive files to Github.
- Github Actions: running workflows upon push, suitable for running tests, building and publishing Docker containers, deploying applications.