# WRCT: A Radio Music Database Development Guide

* [Getting Started](#getting-started)
* [Contributing](#contributing)
* [Commit Message Format](#commit-message-format)
    - [Type](#type)
    - [Scope](#scope)
    - [Subject](#subject)
* [Testing](#testing)
* [Pull Requests](#pull-requests)
    - [Creating A Pull Request](#creating-a-pull-request)
    - [Code Review](#code-review)
* [Adding New Issues](#adding-new-issues)


## Getting Started
To get started developing, do this:

0. (MacOS only) Install [brew](https://brew.sh/), a package manager for MacOS
1. Download Node.js
    - On Ubuntu: In Terminal, run `sudo apt-get install nodejs`
    - On MacOS: In Terminal, run `brew install node`
2. Install [n](https://github.com/tj/n)
    - In Terminal, run `npm install -g n`. If the command says permission denied, run `sudo npm install -g n` and input your password when prompted
3. Use n to install version 6.9.1 of Node by running `sudo n 6.9.1`
    - For the time being, we'll be using this version of Node for development. The reason why we installed it this way as opposed to installing it in step 2 is because we can use n to switch easily to a newer version of Node later
4. Download and setup MySQL
    - On Ubuntu: In Terminal, run `sudo apt-get install mysql-server` and then follow this [configuration guide](https://www.digitalocean.com/community/tutorials/how-to-install-mysql-on-ubuntu-16-04#step-2-—-configuring-mysql)
    - On MacOS: In Terminal, run `brew install mysql` and then follow the "Additional Configuration" described in [this guide](https://gist.github.com/nrollr/3f57fc15ded7dddddcc4e82fe137b58e)
5. Log into the MySQL shell using whatever login and password you created in the previous step. Create a new database `warmd` with the command `CREATE DATABASE warmd;`
6. Clone the repo `git clone https://github.com/malexandert/warmd.git`
7. In the `warmd` directory, under `config`, make a copy of `keys.example.js` and rename it to `keys.js`. In that file, under `development`, replace the host, user, password, database, and charset with `localhost`, your MySQL username, your MySQL password, `warmd` and `utf8` respectively
8. `cd` into the `warmd` directory and run `npm install` to install all dependencies
    - If this returns an error, make sure step 3 succeeded and running `node -v` in your terminal returns `6.9.1`. Should be resolved with issue [#15](https://github.com/malexandert/warmd/issues/15)
9. Run `sudo service mysql start` to start the MySQL database in the background and then run `mysql -u root -p < scripts/schema.sql`. This will populate the MySQL database that you created in step 6 with data that you can test on
10. Open the MySQL prompt using `mysql -u root -p` and entering your root MySQL password when prompted. In the MySQL prompt, run `set global sql_mode='';`
    - This is a workaround for a bug that will be fixed. Some tests won't pass without it.
11. `cd` into `scripts` and run `./gencerts.sh`
12. To start the development server, run `npm start` from the root directory of the project. To run the test suite, run `npm test`

## Contributing
Here's how to contribute to warmd!

0. Make sure your local copy of the repo is up to date!
    ```
    $ git checkout master
    $ git pull
    ```
1. Look at the [Projects page](https://github.com/malexandert/warmd/projects/1) for "WRCT: A Radio Music Database Development Guide". In the "Todo" column, find an open Issue that you want to tackle.
2. Create a branch named `WARMD-n` off of `master`, where "n" is the Issue number that you're trying to fix. For example, if you want to start working on Issue #42, name your branch `WARMD-42`.
    ```
    $ git checkout -b WARMD-n master
    $ git push -u origin WARMD-n
    ```
3. Develop! As you make progress, be sure to commit often to your branch. Also, be sure your commit messages [are formatted properly](#commit-message-format).
    ```
    $ git add changed_file.js
    $ git commit -m "feat(changed_file): add new feature"
    $ git push origin WARMD-n
    ```
4. When you think you're done with your change, [open a Pull Request](#creating-a-pull-request).

## Commit Message Format
This is the format we'll be using for all of our commit messages, borrowed from the [AngularJS Git Commit Guidelines](https://github.com/angular/angular.js/blob/master/CONTRIBUTING.md#-git-commit-guidelines). We'll be sticking to this format to ensure we have a readable and helpful project history, which will make finding bugs much easier. All commit messages will be of the form `<type>(<scope>): <subject>`, with the descriptions for each of these items featured below.


### Type
Must be one of the following:

* **feat**: A new feature
* **fix**: A bug fix
* **docs**: Documentation only changes
* **style**: Changes that do not affect the meaning of the code (white-space, formatting, missing semi-colons, etc)
* **refactor**: A code change that neither fixes a bug nor adds a feature
* **perf**: A code change that improves performance
* **test**: Adding missing or correcting existing tests
* **chore**: Changes to the build process or auxiliary tools and libraries such as documentation generation

### Scope

The scope could be anything specifying place of the commit change. This can either be a single file, like `models/albums`, `controllers/plays`, etc., or a directory, like `config/`, `views/`, etc.

You can use * when the change affects more than a single scope.

### Subject

The subject contains succinct description of the change:
* use the imperative, present tense: "change" not "changed" nor "changes"
* don't capitalize first letter
* no dot (.) at the end

## Testing
**Always write tests for your changes! Pull Requests that add features without testing them will not be merged!** We'll be using [Mocha](http://mochajs.org) for testing both locally and on TravisCI. You can run tests locally using the `npm test` command. By default, this will run all tests, so if you want to run just some tests, or everything _except_ some tests, check out Mocha's [exclusive tests](https://mochajs.org/#exclusive-tests) or [inclusive tests](https://mochajs.org/#inclusive-tests).

## Pull Requests
### Creating A Pull Request
When you're all done with the changes on your branch, [open a Pull Request](https://help.github.com/articles/creating-a-pull-request/). Title the Pull Request "WARMD #n - Subject", where "n" is the number of the Issue you were working on and "Subject" is a short description about the change written according to our [commit message format](#subject). 
* **Note**: If your Pull Request only has one commit inside of it, Github with suggest titling your Pull Request with that same commit message. We want to have a consistent message format, so don't forget to change the suggestion to the format described above.

Set the "base branch" to be `master`, and in the Pull Request body, tag your assigned reviewer or Marcus (@malexandert). If the change is complex, include a short description of what you did or address any concerns your reviewers might have or any assumptions you made while working.
* If you want to take advantage of some of Github's special automation features, reference the number of the Issue using the [special keyword syntax](https://help.github.com/articles/closing-issues-using-keywords/) in the body of the Pull Request. For example, if your Pull Request addresses Issue #42, you can write "Resolves #42" somewhere in the body of the Pull Request. That way, when the Pull Request is merged, Github will automatically close the referenced Issue as well. While this isn't required, it's a pretty easy way to make sure your Issues and Pull Requests stay connected and are closed together.

### Code Review
Your code must be reviewed by at least one person before it is merged with `master`. During this, a reviewer will read your code, make sure your tests pass, and ask questions or give feedback. After a "round" of review, you will have the opportunity to correct any bugs or answer any questions that the reviewer asked. Also, if you notice something before the reviewer points it out, you can still commit to your branch while it is in review. When all of the reviewer's concerns have been addressed and they give you an LGTM ("looks good to me"), your branch will be merged with the `master` branch and your PR will be closed (**do not merge the branch yourself!**). 

## Adding New Issues
We'll be managing our todo list and backlog using Github's built-in [Project boards](https://help.github.com/articles/about-project-boards/) and [Issue management](https://help.github.com/articles/about-issues/). To add a new Issue, follow the steps below:
1. Go to the Issues tab in the repo and click "New Issue".
2. Give the issue a descriptive title. Optionally include a longer description if clarity is needed. 
3. Each Issue has properties associated with it, that you can add if they are appropriate.
    - For the Label, add one that fits the Issue (`feature`, `bug`, `test`, `chore`, etc.)
    - For the Assignee, add one if they exist at the time. Otherwise, leave this blank
    - For the Project, choose "WRCT: A Radio Music Database"
    - For the Milestone, leave this blank unless the Issue is a small part of a bigger milestone 
4. Go to the Projects page, choose the "WRCT: A Radio Music Database" project, and click "Add cards" in the top right corner.
5. Search for the Issue you just created, and move the card to the "Todo" column.
6. As an Issue starts getting worked on and eventually goes into code review and gets finished, move the relevant card to the appropriate column in the Projects board.