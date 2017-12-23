Arbitrarily many people can play on one machine simultaneously or on several machines.

Running the application:

- Navigate to the root of the repository
- Run python main_server.py -f name_of_sudoku
- If no name is given, there will be a default sudoku
- Run python main_client.py -g

If you want to add more sudoku puzzles, do the following
- Create a sudoku puzzle as a csv file (empty fields filled with 0)
- Create another csv file with the solution to the sudoku puzzle
- Put both files in the sudoku/puzzles folder
- It is important that the solution has the same name, with _solution added to it
  - For example if the sudoku puzzle is stored in the file sudoku1.csv then the solution should be in the file sudoku1_solution.csv

___Nickname Dialog___
User chooses a nickname to be used on the game.

![Nickname Dialog](https://github.com/hannesrandow/DS-homework-2/blob/master/images/nickname_dialog.png)

___Server Address Dialog___
User can put in server address or use one of the addresses found by the server discovery code.
 
![Server Address Dialog](https://github.com/hannesrandow/DS-homework-2/blob/master/images/server_dialog.png)

___Games Dialog___
User can create or selected of the available games.

![Games Dialog](https://github.com/hannesrandow/DS-homework-2/blob/master/images/games_dialog.png)

___Game Play___
Cells can be selected and new values inserted.

![Game Play](https://github.com/hannesrandow/DS-homework-2/blob/master/images/gameplay.png)

