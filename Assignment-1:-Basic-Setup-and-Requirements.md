## Deliverables

The TAs will check out your code from GitHub on the specified deadline. They will look at your commit activities and the required pushed changes. The TAs will mark your user stories, estimations, and planned milestones on GitHub on the specified deadline.

## Setting up your environment

We will assume that everyone is familiar with the use of `git` and GitHub for source code management. If you have questions, ask on Piazza.

We will also use [Apache Maven](http://maven.apache.org) for managing dependencies and builds.

### Apache Maven and Maven Eclipse Plugin

We will use Apache Maven to build and manage the dependencies of our Java projects. 

Install Maven on your machine: http://maven.apache.org

If your installation of Eclipse does not have it already, install the Maven Eclipse plugin from the Eclipse marketplace: http://marketplace.eclipse.org/content/maven-integration-eclipse

### Get JPacman

Clone the `JPacman` project onto your machine: `https://github.com/CPEN-321/jpacman-framework`. 

On your machine, goto to the cloned directory and run: `mvn compile`

Then to run the test suites, run: `mvn test`

Maven comes with a rich set of plugins. You can view and learn more about Maven commands at http://maven.apache.org/plugins/index.html

Then you need to install JPacman into your local maven repository: `mvn install`

To import JPacman into Eclipse: in Eclipse, go to `File > Import...`, and choose `Existing maven projects`. Find the `JPacman` directory you have cloned and select it for import.

### Running JPacman

Now from Eclipse, run `org.jpacman.framework.ui.MainUI` as a Java Application in Eclipse.

### Setting up your Own Maven Project

In the remainder, rather than changing the existing JPacman project, you are required to create them within a separate project, which depends on the JPacman project. This separate project should be built with maven too and committed/pushed to GitHub.

1. **Get your own repository**: Use this [Github Classroom link](https://classroom.github.com/group-assignment-invitations/cf8db283b9c9660d255661e4e18d6df6) to create a new repository and team for this task. Only one person per team should use this link to create a team. After a team has been created, other team members should *join that team* by following this link and then selecting the correct team.
3. Run `mvn compile` to make sure everything is working. (You can copy source code files from the main jpacman-framework repository as needed.)
4. Import this project into Eclipse as a Maven Project.
5. In Eclipse, open the `pom.xml` file and add your team members as `<developers>` to the pom. Make sure you add them correctly. The pom should remain valid at all times. An easy way to check this is to run mvn compile in your project folder from the terminal.
6. Explore and learn the structure and code of JPacman. You can start by studying and following the scenarios (in the docs folder).
7. When working in teams, it is important to have a standard code format. In Eclipse, under Properties of your project, choose `Java Code Styling > Formatter`. Set up Eclipse to use the `code-formatter.xml` file (in the `codeformat` directory of your project) as your standard code formatting style. Under Properties, choose `Java > Editor > Save Actions`. Check the "Perform the selected actions on save", and check the "Format source code" box. This will automatically format your code every time you change and save your Java code.
8. Open the `README` file and add a short description of the project.
9. Add, commit, and push these changes to Git/GitHub 

Now you are all set up to start working on your lab assignments.

## Sprint Planning

We will adopt the SCRUM process model for the assignments. Make sure to read and understand how Scrum works.

### Related Reading

* K. Schwaber and J. Sutherland. [The Definitive Guide to SCRUM](http://www.scrumguides.org/docs/scrumguide/v2016/2016-Scrum-Guide-US.pdf).
* M. James. [The SCRUM Reference Card](http://scrumreferencecard.com/scrum-reference-card/).


## Requirements and Issues

Your customer wants you to extend JPacman with **undo** functionality, which is currently missing in JPacman.

In order to understand the requirements, study the artifacts of the original version of JPacman as much as possible (including documents, source code, etc).

### Acceptance Criteria as Scenarios

First, carefully read the article [“What's in a Story"](http://dannorth.net/whats-in-a-story/).

In Agile methods, such as Behaviour-Driven Development (BDD), each high-level user story written as

> Narrative:
> As a [role]
> I want [feature]
> So that [benefit]

is accompanied with Acceptance Criteria, presented as Scenarios. These scenarios are in the form of:

> Scenario 1: Title
> Given [context]
> And [some more context]...
> When [event]
> Then [outcome]
> And [another outcome]...

> Scenario 2: ...

See the file named `scenarios.txt` in the docs folder of JPacman, which includes user stories and scenarios for the current features of the JPacman application.

### Scenarios for Undo

Assume that, we have received this user story from the customer:

**STORY 7 - UNDO**:

As a player, I want to be able to undo a move I regret, including all ghost moves made since my previous move, so that I can continue the game in the state just before my last move.
  
Now, based on this high-level user story, write six (6) proper scenarios (following the Given/And/When/etc pattern given above) capturing different acceptance criteria for the UNDO feature. Give each scenario a unique ID (e.g., 7.1).

Document all these user stories in a text file under the docs directory and name it undo-scenarios.txt. Add, commit and push to your project on GitHub.

## Issue Tracker

GitHub provides an integrated Issue tracker that supports tasks and milestones.

Find **your assignment repository** on Github, then look for the link **Issues**.

You will add a new Milestone for each of the lab assignments, including due dates and Scrum meeting dates. You are free to create more intermediate milestones for your own team if desired.

For each of the six scenarios you have written, create a new issue on your GitHub project page. Each issue should (1) contain the scenario, (2) be assigned to a team member, and (3) be attached to a milestone. 

From now on, for every new item (feature, bug fix, refactoring, etc) you should first create a proper issue and then start working on it. Once you are done with that issue, you should close it properly. This way we can easily see which issues have been closed and which ones remain open for a particular milestone. When sending pull requests make sure to mention the Issue number using `#` and the number.

Example: “this pull request resolves issue #123". This way, GitHub will automatically create a hyperlink to the issue. You can also automatically close issues with this mechanism using verbs like: fixes, resolves, etc. See [this article](http://stackoverflow.com/questions/1687262/link-to-github-issue-number-with-commit-message) on StackOverflow.