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
- Database schema diagrams: Use https://dbdiagram.io/d to visualize tables and their relationships. Remember to commit the definition to the project repo, e.g. under `docs/db-diagram-poc.txt`. Consult their [docs](https://dbml.dbdiagram.io/docs) for annotations.  

## Tools

### Postman for testing API endpoints
https://www.postman.com/downloads/

After starting Postman app, click on `Or continue with the lightweight API client.` to skip creating a new account.

Now you can run a webapp locally, and start sending API requests to `localhost:<port>/api/some/endpoint` via Postman.

Getting started in Postman: https://learning.postman.com/docs/getting-started/overview/

### DBeaver for Database operations
Go to https://dbeaver.io/download/ and choose a DBeaver Community binary.

Upon running DBeaver the first time, it offers a sample SQLite database for exploration. From here, you can browse tables, see their columns, and explore indexes...

You can also explore your own SQLite file usually created as part of our webdev projects.

1. Locate the generated database file, e.g. at `flask-tutorial/tutorial/instance/flaskr.sqlite`
2. From DBeaver's Database Navigator tab on the left, right click > Create > Connection. Select SQLite, and click Open to browse to the `flaskr.sqlite`
3. Hit Finish, the `flaskr.sqlite` should be visible for exploration

You can play with the following operations
- run a SELECT query
- insert a Post
- update a Post
- Create a ERD (Entity Relation Diagrams) to create graphic presentations of database entities and the relations between them (right click on Diagrams at the bottom left, choose Create New ER Diagram, and select Post and User tables)


Examples

```
INSERT INTO user (username, password ) VALUES('guest', 'guest')

INSERT INTO post (author_id, title, body) VALUES (1, 'First post', 'This is some text')

```

### Docker Desktop for running Docker and Kubernetes
https://docs.docker.com/desktop/setup/install/mac-install/