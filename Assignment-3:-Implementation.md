## Adding Undo Functionality

In this part of the assignment, we will extend JPacman's functionality in a test-driven manner. The functionality to add is an `undo` button. This is somewhat tricky to add, as this functionality crosscuts the (layered) design of the framework.

To be able to write acceptance tests for the extended Pacman we are going to make, we first need to create a new top level main class (`UndoablePacman`) containing the UI and links to a Pacman game that knows how to `undo` moves (if you did this step in the previous assignment, you don’t need to create `UndoablePacman` again). This involves the following steps:

1. Create a new top level main class (`UndoablePacman`), which extends the frameworks `MainUI`;
2. Give it an empty `void undo()` method, which we will implement in TDD-style. 

Next we’re going to turn the acceptance scenarios into test cases.

###  Acceptance Tests for Moving The Player (Given)

The following piece of code is an acceptance test class for player moves, containing test cases for all scenarios for **STORY 2 - MOVE THE PLAYER**.

As you can see, we have extended the framework's `AbstractAcceptanceTest`. Copy and paste this test class in your project (under `src/test/java/...`). Make sure it compiles.

```java
public class MovePlayerStoryTest extends AbstractAcceptanceTest {
  @Test
  public void test_S2_1_PlayerMoves() {
    Tile emptyTile = tileAt(1, 0);
    // given
    getEngine().start();
    assertEquals(1, getPlayer().getTile().getY());
    // when
    getEngine().up();
    // then
    assertEquals(emptyTile, getPlayer().getTile());
  }
  
  @Test
  public void test_S2_2_PlayerEats() {
     // given
    getEngine().start();
    // when
    getEngine().left();
    // then
    assertThat(getPlayer().getPoints(), greaterThan(0));
  }
  
  @Test
  public void test_S2_3_PlayerDies() {
    // given
    getEngine().start();
    // when
    getEngine().right();
    // then
    assertFalse(getPlayer().isAlive());
  }
 
  @Test
  public void test_S2_4_PlayerWall() {
    Tile nextToWall = tileAt(1, 0);
    // given
    getEngine().start();
    getEngine().up(); // move next to Wall
    assertEquals(nextToWall, getPlayer().getTile());
    // when
    getEngine().left();
    // then still next to wall.
    assertEquals(nextToWall, getPlayer().getTile());
  }
  
  @Test
  public void test_S2_5_PlayerWins() {
    // given
    getEngine().start();
    getEngine().left();  // eat first food
    getEngine().right(); // go back
    getEngine().up();    // move next to final food
    // when
    getEngine().right(); // eat final food
    // then
    assertTrue(getUI().getGame().getPointManager().allEaten());
  } 
}
```

###  Acceptance Tests for Undo

Now, turn your undo user story scenarios into acceptance test cases. Since several of your scenarios will be based on scenarios for the player, you can extend the acceptance test class MovePlayerStoryTest for player moves (given above):

1. Create an `UndoStoryTest` class extending `MovePlayerStoryTest` class, and hence also the framework’s `AbstractAcceptanceTest`.
2. Run your `UndoStoryTest` with `JUnit`. This should execute all your (inherited) player move acceptance tests. All tests should pass.
3. Override the inherited `AbstractAcceptanceTest.makeUI()` (factory) method to create an `UndoablePacman` instance.
4. Override the inherited `AbstractAcceptanceTest.getUI()` to return the `UndoablePacman` created. (To avoid a type cast, ensure `makeUI` stores its result in a variable that can be accessed by `getUI()`).
5. Run the test suite. All tests should pass, but this time they are applied to your own (newly created) version of Pacman.
6. Write tests cases corresponding to your own undo scenario’s that you wrote for Assignment 1. Your test method names should trace back to your user story scenarios. Use `getUI()` to invoke `undo`, and the various accessor methods from the `getEngine()` to invoke other functionality.
7. Run the test suite. Since we have NOT implemented `undo` yet, your new tests will fail.
Commit and push your test classes into GitHub.

### Wiring in and Testing a new Game Subclass

Next, we need to create a subclass of `Game` capable of dealing with `undo`. This requires creating a class, adjusting the factory to produce instances of this class, and rewiring the test suite for the game class to verify that the subclass you’re creating is indeed LSP-compliant. (LSP: Leskov Substitution Principle. See your notes from CPEN 221.) Conduct the following steps to create your `UndoableGame` and to wire it to the proper other classes:

1. Create a subclass of Game, calling it `UndoableGame`.
2. For now, add an empty method `undo`.
3. Override the `movePlayer()` and `moveGhost()` methods. For now, just add a call to their `super` counter parts ensuring the same functionality is kept.

Next, ensure the factory creates your new type of game:

1. Create a subclass of `DefaultGameFactory`.
2. Override the factory’s `makeGame` to create and return an `UndoableGame` instead.
3. Override the factory’s `getGame` to return the undoable game created by `makeGame`.

Now we can create an `UndoableGameTest` with unit tests for this new implementation:

1. Create a new test class called `UndoableGameTest`, and let it extend the framework’s `model.GameTest`. Run the test suite.
2. Change `UndoableGameTest` so that it makes use of your new game: Override `makePlay`, giving it `UndoableGame` as return type, using the appropriate factory.
3. Now you can run the game test suite on instances of your new `UndoableGame` which we are going to implement. 

All `UndoableGameTest` test cases (inherited from `GameTest`) should pass at this moment.

Finally, you can let the main UI and acceptance test suite make use of your new game implementation:

1. Adjust your `UndoablePacman` UI class to make use of the new factory. Hint: you will need to use the
`MainUI.withFactory()` method to setup the factory, create a setup method to do this.
2. Override your UI class’s `getGame()` method to return the game created in your own factory.
3. Extend your `UndoStoryTest` so that its `makeUI()` also uses the undoable factory.
4. Run your `UndoStoryTest`. Again, all new test cases will fail, but your old ones will pass, this time on a new version of your game that also includes your new `UndoableGame` object.

### Implementing the new (undoable) Game

With all the plumbing and wiring in place, and passing test suites for the old functionality, we can start implementing new functionality in a test-driven manner.

Proceed as follows:

1. Pick the simplest failing acceptance test.
2. Think (design) how your `UndoableGame` could implement the missing functionality (hopefully you did this already in the previous assignment!).
3. Add (failing) unit tests (for example to `UndoableGameTest`) representing your design plan.
4. Implement the functionality until the tests pass.
5. Repeat from step 3 until your acceptance test passes.
6. Refactor your design and clean up your code if necessary.
7. Repeat from step 1 until all acceptance tests for all your undo scenarios pass.

Some hints:
* You’ll probably want an explicit `Move` class with appropriate subclasses for different types of moves.
* You’ll probably need a stack of moves;
* The `GameTest` class makes use of `docs/move-decision.xlsx` to decide what to test. You could create a similar decision table for `undo` functionality.
* Upon `undo`, make sure to stop the `PacmanInteraction` machine using the `MainUI.eventHandler()` method to pause the game.
* Use `Game.NotifyViewers()` to update observers of changed state(s). Implement the undo feature in the TDD style outlined above.

## Submission and Demo

Commit and push all your code to GitHub. A **working** demo needs to be shown to the TAs on the scheduled _Working Demo_ meeting.