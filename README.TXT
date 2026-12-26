CONSOLE SNAKE GAME IN JAVA

PURPOSE
A text-based Snake game that stores the snake in a custom generic array list instead of Java's built-in ArrayList.

FILES
SnakeGame.java      Game logic: input, movement, food, collisions, drawing.
MyArrayListHM.java  Generic list backed by an array that holds up to 100 elements.
SnakeTest.java      Starts the game.

HOW TO PLAY
Type W (up), A (left), S (down) or D (right), then press Enter. The snake moves one cell per entry.
Eating food (*) adds one to your score and length. H is the head and b is the body.
The edges wrap around (requirement 11), so crossing a wall does not end the game, although requirement 6 mentions walls. The game ends if the snake runs into itself, and you win if it fills the 10x10 board. Moving into the current tail cell or reversing also counts as a collision (except when the snake is one cell long).

HOW IT WORKS
The head is at index 0 of the list. Each move adds a new head. Unless food was eaten, the last element (tail) is removed.
The board is drawn from a 2D char array before every move.

CONCEPTS
Generics, arrays, encapsulation, list insertion and removal, loops and 2D arrays. The list also provides a bubble sort, which the game does not use.

HOW TO RUN
  javac *.java
  java SnakeTest
