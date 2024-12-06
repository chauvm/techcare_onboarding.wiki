# Repository
## Github settings
### Create a Pull Request Template
A GitHub Pull Request (PR) template is a predefined format that helps standardize the information provided when creating a pull request. It ensures that requesters have done everything needed (such as writing unit tests) as well as makes it easier for reviewers to understand the changes and their context.

To add one or more Pull Request Templates to our project repo, pick a template in techcare_onboarding's `.github/` and follow [this instruction](https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests/creating-a-pull-request-template-for-your-repository).

### Branch protection
This is usually done by TechCare staff. Collaborators are discouraged from merging their changes directly to the `main` branch--an approved PR is required. In addition, a PR should pass all status checks before merging, although under some circumstances they can force merge their changes into `main`.

## Project repo

Common tools to start a repo:
- cookiecutter: project template https://github.com/cookiecutter/cookiecutter
- precommit: run lint and other santity tests for git commits https://pre-commit.com/
- language specific environment management: For Python, use venv to create a repo's Python environment and define Python dependencies in requirements.txt. Avoid running `pip install <library>` directly on your system.
- .gitignore: Use sites such as https://www.toptal.com/developers/gitignore to generate `.gitignore` file to avoid accidentally committing system files or sensitive files to Github.
- Github Actions: running workflows upon push, suitable for running tests, building and publishing Docker containers, deploying applications.