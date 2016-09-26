## Measure code coverage

Low code coverage is a sign of poor testing. To measure code coverage, we’ll use EclEmma. Install the EclEmma Eclipse plug-in (http://www.eclemma.org/installation.html).

Using EclEmma, measure the total coverage of the code you have written for JPacman by running your test suite (Coverage as → JUnit Test, EclEmma plugin). Report the coverage percentage in a PDF document and explain what code portions of your `UNDO` feature are not tested. Reflect on the consequences of uncovered code.

To get correct coverage results, make sure to clear/remove previous sessions each time in EclEmma’s coverage view.

## Refactoring

Refactor and clean up any code smells that are in your code. Use [this appendix of code smells and refactorings](https://www.dropbox.com/s/7xvzjv7ixc5cb8x/smells-reference.pdf?raw=1) as a reference for spotting and resolving smells.

You could also use an Eclipse plugin like [JDeodrant](http://jdeodorant.com/) to search for code smells. Once you have spotted a code smell, you can use Eclipse's [refactoring support](http://help.eclipse.org/neon/index.jsp?topic=%2Forg.eclipse.jdt.doc.user%2Freference%2Fref-menu-refactor.htm) to perform the refactoring step.

In your PDF document, report which smells you detected in your code with some code examples, and explain how you refactored them to have a cleaner more maintainable codebase.

## Formatting

Make sure all your source code is formatted according to the `code-formatter.xml` standard. If you followed the instructions of the first assignment, this should have already been taken care of. In your report, explain why it is important to adopt and use a code formatting standard for your project.

## Submission

Commit all your code changes to GitHub by the given deadline. Submit your report on code coverage and refactoring as part of the `docs` directory.