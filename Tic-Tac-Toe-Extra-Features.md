## Tic Tac Toe Extra
Note: Complete the regular tutorial first

### Step 8 - Backgrounds

In an earlier step, I mentioned a better way to draw the background, we can do this using CustomAsset. Add this to the TicTacToe class
```
AssetsClass astVars;
CustomAsset m_Background = CustomAsset(40, 20, astVars.get_bmp_as_direct_colour_class_array(L"EngineFiles\\Bitmaps\\Background.bmp", 20, 20));
```

Now we need to create a background.bmp to use here. In any paint software, create a grid larger than 20x20 and fill it with a colour that has the RGB values of (204,204,204). Save this to the Bitmaps folder as Background.bmp.

![Aseprite](https://github.com/Ritalin4Kidz/Custom-Console/blob/master/Wiki_Images/TicTacToe/Aseprite.PNG)

Replace the background drawing code in window_draw_game with
```
window = m_Background.draw_asset(window, Vector2(0));
```

Make sure to add this in TicTacToeSYDE.cpp before the main loop starts
```
GdiplusStartup(&gdiplusToken, &startupInput, 0);
```

When you run it, it should look like this

![SixthProgram](https://github.com/Ritalin4Kidz/Custom-Console/blob/master/Wiki_Images/TicTacToe/SixthProgram.PNG)

### Step 9 - Keeping A Win Tally

Add these variables to the TicTacToe class

```
SYDELabel m_WinnerLabel_Player1 = SYDELabel("Player 1 Wins: 0", Vector2(20, 16), Vector2(20, 1), BLACK, true);
SYDELabel m_WinnerLabel_Player2 = SYDELabel("Player 2 Wins: 0", Vector2(20, 17), Vector2(20, 1), BLACK, true);
SYDELabel m_WinnerLabel_Drawn = SYDELabel("Drawn Games: 0", Vector2(20, 18), Vector2(20, 1), BLACK, true);
int play1wongames = 0;
int play2wongames = 0;
int drawngames = 0;
```

We can then adjust the winner check to adjust these values
```cpp
if (CheckWinner(Player1))
{
	winner = true;
	m_WinnerLabel.setText("Player 1 Wins");
	play1wongames++;
	m_WinnerLabel_Player1.setText("Player 1 Wins: " + to_string(play1wongames));
}
if (CheckWinner(Player2))
{
	winner = true;
	m_WinnerLabel.setText("Player 2 Wins");
	play2wongames++;
	m_WinnerLabel_Player2.setText("Player 2 Wins: " + to_string(play2wongames));
}
turns++;
if (turns > 8)
{
	m_WinnerLabel.setText("Game Is Drawn");
	drawngames++;
	m_WinnerLabel_Drawn.setText("Drawn Games: " + to_string(drawngames));
}
```

Lastly, draw these values to the screen in window_draw_game
```
window = m_WinnerLabel_Player1.draw_ui(window);
window = m_WinnerLabel_Player2.draw_ui(window);
window = m_WinnerLabel_Drawn.draw_ui(window);
```

Our game will now look like this

![SeventhProgram](https://github.com/Ritalin4Kidz/Custom-Console/blob/master/Wiki_Images/TicTacToe/SeventhProgram.PNG)

### Step 10 - Click Controls

Add this in TicTacToeSYDE.cpp before the main game loop
```
SYDEGamePlay::EnableClicking(hOut);
```

Change the atPos function to return a negative value piece on default, and create a similar getBoardPos function
```cpp
TicTacToePiece TicTacToe::atPos(Vector2 pos)
{
	for (int i = 0; i < m_Board.size(); i++)
	{
		if (pos == m_Board[i].getBoardPos())
		{
			return m_Board[i];
		}
	}
	return TicTacToePiece(-1, Vector2(-1, -1));
}

TicTacToePiece TicTacToe::atBoardPos(Vector2 pos)
{
	for (int i = 0; i < m_Board.size(); i++)
	{
		if (pos == m_Board[i].getPos())
		{
			return m_Board[i];
		}
	}
	return TicTacToePiece(-1, Vector2(-1, -1));
}

```

Move the code underneath CheckMarker == "--" into a function called AddMarker()
```
void TicTacToe::AddMarker(Vector2 pos)
{
	if (Player1Turn)
	{
		MarkerAtPos(pos, Player1);
	}
	else {
		MarkerAtPos(pos, Player2);
	}
	//CHECK FOR WINNER
	if (CheckWinner(Player1))
	{
		winner = true;
		m_WinnerLabel.setText("Player 1 Wins");
		play1wongames++;
		m_WinnerLabel_Player1.setText("Player 1 Wins: " + to_string(play1wongames));
	}
	if (CheckWinner(Player2))
	{
		winner = true;
		m_WinnerLabel.setText("Player 2 Wins");
		play2wongames++;
		m_WinnerLabel_Player2.setText("Player 2 Wins: " + to_string(play2wongames));
	}
	turns++;
	if (turns > 8)
	{
		m_WinnerLabel.setText("Game Is Drawn");
		drawngames++;
		m_WinnerLabel_Drawn.setText("Drawn Games: " + to_string(drawngames));
	}
	Player1Turn = !Player1Turn;
}
```

and change the control function to look like this
```
if (SYDEKeyCode::LEFT_CLICK_MOUSE._CompareState(KEYDOWN))
{
	if (atBoardPos(SYDEKeyCode::GetLastClickPosition()).getValue() != -1)
	{
		if (atBoardPos(SYDEKeyCode::GetLastClickPosition()).getMarker() == "--")
		{
			AddMarker(atBoardPos(SYDEKeyCode::GetLastClickPosition()).getBoardPos());
		}
	}
}
if (SYDEKeyCode::get_key(VK_SPACE)._CompareState(KEYDOWN))
{
	if (atPos(m_Cursor.getPos()).getMarker() == "--")
	{
		AddMarker(m_Cursor.getPos());
	}
}
```
Since we can click anywhere on the console, we want to make sure we are not being returned the default marker, before changing the board piece.

This allows for click key states to occur, however since it is based on the position of the marker & click, it will only work for the leftmost "-" in each board piece.

### Step 11 - Make It Look "Professional"