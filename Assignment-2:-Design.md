## Undo in JPacman

Based on the requirement elicited from the customer, the functionality to add is an `undo` button. This is somewhat tricky to add, as this functionality crosscuts the (layered) design of the JPacman framework. Before jumping into the coding step, we need to study the current design, including the relations between the different layers and components. Once we have a good understanding of the current design and implementation, we need to design the new extension, namely the `undo` feature.

### Design with Extensibility
A requirement of this and the following assignments is that we cannot touch the existing classes of JPacman for implementing the undo functionality. We are required to extend the original version of JPacman. This should have been obvious by now because of the way we have set up our own JPacman extension: we are using Maven and have declared a dependency on the original version of JPacman (see your `pom.xml`). All your designs, test code, and implementation should strictly follow this requirement.

### Undo Class Diagram

To be able to run and test our (soon to be) extended JPacman, we first need to create a new top level main class (lets call it `UndoablePacman`) containing the UI and links to a Pacman Game that knows how to undo moves (which you will design and implement). Just to help you with the first step:

1. You need to create a new top level main class (`UndoablePacman`), which extends the original framework’s `MainUI`;
2. Give this new class an empty `void undo()` method, which you will implement in TDD-style in the next assignment.

Now study the source code of original JPacman and think about how you can extend the game with undo functionality and which classes need to be extended in a way that you can run the new version through the new `UndoablePacman` main class.

Draw a UML class for this new undo extension. Think about inheritance, associations, and multiplicity.
You model should include existing JPacman classes and show how the undo feature uses or extends them. It should also contain any new classes you introduce to implement the functionality.

Name your UML class diagram `undo-class-diagram.pdf` and put it in the `docs` directory. Your diagram must be in PDF format (other formats are not accepted). Commit and push it to GitHub!

You are free to use any UML tool that is available to you. Next to checking for correctness, we will look for clean, understandable designs. You should also include a short (half a page) textual description of the class diagram.

## Maven project structure

For this and the remaining assignments: all your code should be placed in the following directories starting from the root:

* All the Java source code should be under `src/main/java`.
* All the Java code you write should be under the package `ca.ubc.jpacman` under `src/main/java`.
* All the test code should go under `src/test/java`.
* Each test class should be placed in the package of the Java class it is testing under `src/test/java`.

*This is the structure dictated by Maven to have consistent structures across Java projects.*

----

Always commit and push your changes to GitHub! Remember to use branches and send pull-requests. Your UML model should be in PDF format and committed/pushed to the `docs` directory by the deadline.