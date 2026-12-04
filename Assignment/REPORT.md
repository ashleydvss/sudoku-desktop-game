# Assignment COMP 3350 - Report

GitHub Repository link: https://github.com/ashleydvss/sudoku-desktop-game

## Activity 1: Getting the System Running

The environment used:
- Java version: originally JDK 17.0.8 LTS, updated to JDK 21 during setup
- IDE: VSCode
- OS: Windows 11 Powershell

I started by reviewing `README.md` and running `mvn install` from the project root.

**First issue:**
The first build failed on `ModelProject (default-testCompile) with Fatal error compiling: error: release version 21 not supported`, however, my environment was defaulting to JDK 17.0.8. So, I resolved this by switching my system environment variable (`JAVA_HOME`) to JDK 21 and re-running `mvn install`.

![build error](image.png)

**Second issue:**
With JDK 21 active, `ModelProject` and `DaoProject` compiled and passed all unit tests, but the build failed during the `JdbcDaoProject` compilation phase with 18 symbol/type mismatch errors (e.g., `cannot find symbol: variable VERSION_3_21`)

![alt text](image-1.png)

The Maven warnings showed `'build.plugins.plugin.version' for org.jooq:jooq-codegen-maven is missing` at line 90 of `JdbcDao/pom.xml`. The problem comes from having incompatible older `org.jooq` runtime dependency, so having a specific `<version>` tag matched the project's dependency version so that the project can compile cleanly.

So, to identify the exact `org.jooq` version used by the project, I ran `mvn dependency:list | Select-String "jooq"` and it outputs `org.jooq:jooq:jar:3.19.x:compile`. So, the version I put in the version tag is 3.19. Application is then re-run by running `mvn install`.

![alt text](image-2.png)

Project is now built successfully. Run `mvn javafx:run -pl View` as per the README.md's running instructions:

![alt text](image-3.png)

And the application successfully runs.

## Activity 2: Understanding the System

Unlike how we learn software engineering in this course, this project does not have a formal non-technical artifacts such as product vision statement and user stories. By inspecting the README and this legacy codebase, I can conclude that:

- **Problem Solved:** solving a traditional pen and paper Sudoku so that users can play Sudoku on the convenience of their own laptop. The traditional way does not offer a way to automate number generation or the scale of difficulty, including a way to save or load multiple games. Of course traditionally, people can simply save the sudoku paper and re-write the map/puzzle from scratch if they'd like to reply the game, but it's simply inconvenient and a waste of paper. 

    This application can also be downloaded for offline casual gaming. It's a simple Sudoku game without any online-game pressures or levelings.

- **Major Features:** 
    - Switch languages between English and Polski (i18n)
    - Difficulty selection of Easy, Medium, or Hard. Each varies by removing varying numbers of cells from a solved grid. Ex: the Easy difficulty would have more numbers filled in the grid than one from Hard so the user can't guess as fast/easily which number is the correct one on a certain cell
    - Persistence save & load by letting users saving in-progress or completed boards to local storage (through file serialization or an embedded database using JDBC/jOOQ) and reloading them later on so that users can continue their progress
    - Finally, the Sudoku interactive game itself. Users can select the cell on the 9x9 grid, enter numbers 1-9 (with validation: not allowing a user to enter anything else other than numbers 1-9 on the keyboard), and receive right/wrong rule feedback.

- **User interacts by:** the provided GUI after running the command `mvn javafx:run -pl View` in the terminal. The GUI is a JavaFX window that lets the user controls the desired difficulty level, start a new puzzle, load a previously saved board, and changing the language from English to Polski, vice versa. 

    During gameplay, the user can click on an empty editable cell in a 9x9 board and input one digit from the keyboard. Pre-filled numbers, however, are clickable/unlocked so that the user can still modify the puzzle. At any point, the user can click the save/load button to perist and load to/from the local database.
    
    However, I do notice that there is no 'back' button from the in-game session to the main menu. This could be intentional to make sure user's progress does not go missing by clicking accident. However, even after the user saves the game to local filesystem or to the database, the page does not go back to the homepage. This means the user must press the 'X' button on the Windows frame, then re-run the start command to restart the app or start a new game.

    **Proving UI modification works:**

    ![alt text](image-4.png)

    Changed from "Lodz University of Technology" to be "Lodz University of Ashley Davis". The file path responsible for this change is `\sudoku-desktop-game\View\src\main\java\sudoku\view\bundles\EnglishAuthorsResourceBundle.java` at line 10.

## Activity 3: Architecture Exploration and Reflection

Architectural style seems to be similar to MVC from how the folder is structured. The project contains Dao-s folder, /model, and /view folders which indicates the ModelViewController architecture. However, the controller's direct involvment in game setup and persistence doesn't strictly adhere to MVC.

- The Model `../Model/src/main/java/sudoku/model/models` folder contains domain model entities and containers that represens the Suodku board and algorithms.
- The `../Dao` folder contains persistance interface (like `Dao\src\main\java\sudoku\dao\interfaces\Dao.java`), its impelmentation (`Dao\src\main\java\sudoku\dao\models\FileSudokuBoardDao.java`), and factory class to create instances of sudoku boards.
- The `../JdbcDao` folder contains the relational datbaase persistence using JDBC and jOOQ records/tables. The schema is listed in this Markdown file (`JdbcDao\src\main\java\sudoku\jdbcdao\database\database-schema.md`)
- The `../View` folder is the entry point and all the things related to UI

There is some separation between the UI and game logic where SudokuBoard performs board validation, and the DAO classes handle persistence rather than putting file/database operations in the model. However, the separation is incomplete. For example, GameController creates the solver and board, builds the grid, processes cell input, checks for game compltion, and chooses save strategies. This means changes to gameplay behavior or UI interaction may both involve the controller.

High coupling seems to occur from database access from the UI. `SaveSudokuBoardToDatabaseStrategy` uses the DAO factory and refers to the concrete JDBC DAO. If the database implementation or database location changes, this UI code may need changes too. The factory and common Dao interface provide some abstraction, but the concrete-type checks reduce its benfit:
![alt text](image-5.png)

Cohesion is strong in `Model\src\main\java\sudoku\model\models\SudokuBoard.java` since the main responsibilites relate to representing a baord of a Sudoku. This is also one of the most intuitive places to figure out which class would represent the board, so I'd say cohesion is quite high here. Low cohesion seems to be weaker in `View\src\main\java\sudoku\view\GameController.java` since it combines UI, input handling, game setup, and saving all in one class.

Overall, the package management makes the system quite easy to unerstand and replace. Maintainence is still harder since the UI classes know the concrete persistence implmentations. It's not fully decoupled but it's good enough for small changes.

## Activity 4: Testing and build state
There are tests for each of the package in the repository except for View. We have: `Model\src\test\java`, `Dao\src\test\java\sudoku\dao`, and `JdbcDao\src\test\java\sudoku`. Ran `mvn test` from the repository root as the README.md suggests me do. All of tests are runnable & already pass. 

Reactor summary: 45 Model tests passed, 2 Dao tests passed, and 5 JdbcDao tests passed.
![alt text](image-6.png)

I used a custom command to check for which tests has passed since running just `mvn test` doesn't provide pagination and it doesn't allow me to scroll back far enough to see all the tests results.
![alt text](image-7.png)

I instinctively picked `Model\src\test\java\models\SudokuBoardTest.java` file to add one automated JUnit unit test case since it's the easiest one to envision its test cases and expected outputs. The function I add is the following:

![alt text](image-8.png)

...where it checks if an empty board is not complete, a solved board is complete, and removing a value makes it incomplete again. This is a unit test since it doesn't involve touching other layers of the repo. 

## Activity 5: Identifying a maintanence opportunity

One interface design flaw: user cannot return to the main menu through the app (there's no 'back') button after pressing 'Play new game' or 'Load game'. They'd have to restart the application just to start another game or load a diffrent one.

No back button visible when pressing Play:
![no back button visible](image-9.png)

However, I'm not sure if this is an intentional feature from the owner since in a way, this helps the players not accidentally losing their progress.

This change would affect the View package since we'd need to add a navigation button. Some possible files to be updated is `View/src/main/resources/sudoku/view/SudokuGame.fxml` and `View/src/main/java/sudoku/view/GameController.java` to handle the action of button getting clicked. 

The main architectural risk is accidentally losing a player’s progress or breaking the existing save and menu-to-game flows while changing scene navigation. I would protect the change with tests or focused manual checks that verify the game screen can return to the menu, that starting or loading a game still works, and that leaving with unsaved progress is handeld as intended.

## Activity 6: Overall Maintainability Assessment

Based on the Git history available in this repository, the latest original project-development commits I found were from June 2024. This is a limited conclusion based on the history I inspected. If future maintenance is needed, it may be difficult to rely on upstream fixes or documentation updates without first checking whether the original project is sitll supported.

I encountered technical debt during setup as well as in the code. The root Maven configuration targets Java 21, but my environment initially used Java 17, so the first build failed until I changed JDKs. I also had to diagnose and resolve a jOOQ version/configuration mismatch before the full project built. These experiences suggest that a new maintainer needs to understand Maven, Java versions, and dependency configuration to get started. The application is also launched from a terminal and even though that is reasonable for development, it makes the project less approachable for users who are not comfortable with command-line tools or troubleshooting build errors. The user also needs to know how to clone the repository from GitHub because this program doesn't seem to be runnable elsewhere (at least, per README.md's instruction). So, a user that does not have experience with using terminal and some programming knowledge, there's a learning curve that they have to go through.

The code has some good foundations. The separate `Model`, `Dao`, `JdbcDao`, and `View` modules help locate responsibilities. `SudokuBoard` has strong cohesion because it represents the board and provides board-related operations such as validity and completion checks. The shared `Dao` interface and `SaveSudokuBoardStrategy` subclasses also provide useful abstractions for file and database saving. These boundaries make it easier to understand and change some parts of the system independently.

However, some SOLID principles are only partly followed. `GameController` handles UI setup, user input, new-board creation, completion checks, and save dispatch, giving it several reasons to change and weakening the Single Responsibility Principle. `SaveSudokuBoardToDatabaseStrategy` accepts a `Dao<SudokuBoard>` but also checks for the concrete `JdbcSudokuBoardDao`; this weakens Dependency Inversion because UI-layer code remains aware of a particular database implementation. The save strategy subclasses are some examples toward the Open/Closed Principle, since another save approach could be represented by another strategy, but the UI still selects concrete strategies directly. `DifficultyEnum` is another small maintainability concern: it has a TODO about board size, while the implementation hardcodes the size as 9. That makes the difficulty logic less adaptable if the board representation changes.

Long-term extension would be moderately difficult. Changes confined to the model or an existing DAO implementation should be more manageable because of the module boundaries. Features that cross UI, game logic, and persistence are riskier since developers may need to update multiple classes, and the lack of automated View tests makes regressions in controllers and navigation harder to catch. In my test run, all 52 tests passed across the Model, Dao, and JDBCDao modules, which provides useful protection for those areas. I found no automated tests for the View module, leaving UI flows without that protection. The missing way to return to the main menu, described in Activity 5, is one example of a flow that would benefit from testing. Another gameplay issue I noticed is that the pre-filled numbers in a newly generated puzzle can be changed or deleted. In `GameController.createTextField`, all cells are made editable and there is no check to lock the starting numbers which doesn't really make this game a Sudoku anymore (poeple can just cheat out the answer). The game should preserve which values are original numbers and prevent those cells from being edited, so this behavior should also be checked when saving and loading a board.

I would say incremental improvement rather than a major refactor. The project already has useful module boundaries and passing tests, so replacing the architecture would add regression risk without being necessary to address the issues identified. Smaller steps—reducing `GameController` responsibilities, removing concrete JDBC checks from UI-layer code, making board-size assumptions explicit, locking original puzzle clues, and adding tests for important UI flows—would improve maintainability while preserving working behavior. Clearer setup instructions and a simpler way to launch the application would also make onboarding easier for future maintainers and less technical users.