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

![EighthProgram](https://github.com/Ritalin4Kidz/Custom-Console/blob/master/Wiki_Images/TicTacToe/EighthProgram.PNG)

### Step 11 - Make It Look "Professional"

Add this before the window initialization to change the title of the window

```
LPCWSTR title = L"Tic Tac Toe";
SetConsoleTitleW(title);
````

We'll also need to make the cursor not appear if you're clicking around, add this variable to the class
```
bool showCursor = true;
```

In every keyboard press (except for R), make the showCursor state true
```cpp
if (SYDEKeyCode::get_key(VK_RIGHT)._CompareState(KEYDOWN))
{
	showCursor = true;
	if (m_Cursor.getPos().getX() < 2)
	{
		m_Cursor.SetPos(Vector2(m_Cursor.getPos().getX() + 1, m_Cursor.getPos().getY()));
	}
}
```

and in the mouse click, make it false
```cpp
if (SYDEKeyCode::LEFT_CLICK_MOUSE._CompareState(KEYDOWN))
{
	showCursor = false;
	if (atBoardPos(SYDEKeyCode::GetLastClickPosition()).getValue() != -1)
	{
		if (atBoardPos(SYDEKeyCode::GetLastClickPosition()).getMarker() == "--")
		{
			AddMarker(atBoardPos(SYDEKeyCode::GetLastClickPosition()).getBoardPos());
		}
	}
}
```

And lastly, change the draw cursor to this
```
if (showCursor)
	window = m_Cursor.draw(window, atPos(m_Cursor.getPos()).getPos());
```

Congratulations, your Tic Tac Toe game is now cooler

![FinalProgram](https://github.com/Ritalin4Kidz/Custom-Console/blob/master/Wiki_Images/TicTacToe/FinalProgram.PNG)

### Step 12 - Final Code

#### TicTacToe.h

```cpp
#pragma once
#include <iostream>
#include <string>
#include <vector>
#include <math.h>
#include "SYDEstdafx.h"

using namespace std;
class TicTacToePiece {
public:
	TicTacToePiece(int val, Vector2 pos) { m_Value = val; m_BoardPos = pos; }
	virtual ~TicTacToePiece() {}
	int getValue() { return m_Value; }
	void setPos(Vector2 pos) { m_Pos = pos; }
	Vector2 getPos() { return m_Pos; }
	Vector2 getBoardPos() { return m_BoardPos; }
	void setMarker(string marker) { m_Marker = marker; }
	string getMarker() { return m_Marker; }

private:
	int m_Value;
	Vector2 m_BoardPos;
	string m_Marker = "--";
	Vector2 m_Pos;
};

class Cursor {
public:
	Cursor();
	virtual ~Cursor() {}
	ConsoleWindow draw(ConsoleWindow window, Vector2 pos);
	void SetPos(Vector2 a_Pos) { m_Pos = a_Pos; }
	Vector2 getPos() { return m_Pos; }
private:
	Vector2 m_Pos;
	ColourClass Colour;
};

class Player {
public:
	Player(string Marker);
	virtual ~Player() {}
	string getMarker() { return m_Marker; }
	void AddValue(int val) { values.push_back(val); }
	vector<int> GetValues() { return values; }
	void clearVals() { values.clear(); }
private:
	string m_Marker;
	vector<int> values = vector<int>{};
};

class TicTacToe : public SYDEWindowGame {
public:
	TicTacToe();
	virtual ~TicTacToe() {}

	ConsoleWindow window_draw_game(ConsoleWindow window, int windowWidth, int windowHeight) override;
	ConsoleWindow draw_board(ConsoleWindow window);

	void MarkerAtPos(Vector2 pos, Player& player);

	void GameControls();
	void AddMarker(Vector2 pos);

	TicTacToePiece atPos(Vector2 pos);
	TicTacToePiece atBoardPos(Vector2 pos);
	bool CheckWinner(Player player);

private:
	Cursor m_Cursor;
	vector<TicTacToePiece> m_Board;
	Player Player1 = Player("><");
	Player Player2 = Player("()");
	bool Player1Turn = true;
	bool winner = false;
	SYDELabel m_WinnerLabel = SYDELabel("Game In Progress", Vector2(0, 19), Vector2(20, 1), BLACK, true);

	SYDELabel m_WinnerLabel_Player1 = SYDELabel("Player 1 Wins: 0", Vector2(20, 16), Vector2(20, 1), BLACK, true);
	SYDELabel m_WinnerLabel_Player2 = SYDELabel("Player 2 Wins: 0", Vector2(20, 17), Vector2(20, 1), BLACK, true);
	SYDELabel m_WinnerLabel_Drawn = SYDELabel("Drawn Games: 0", Vector2(20, 18), Vector2(20, 1), BLACK, true);
	int play1wongames = 0;
	int play2wongames = 0;
	int drawngames = 0;

	AssetsClass astVars;
	CustomAsset m_Background = CustomAsset(40, 20, astVars.get_bmp_as_direct_colour_class_array(L"EngineFiles\\Bitmaps\\Background.bmp", 20, 20));
	int turns = 0;

	bool showCursor = true;
};
```

#### TicTacToe.cpp

```cpp
#include "TicTacToe.h"

Cursor::Cursor()
{
	m_Pos = Vector2(0, 0);
	Colour = DARKBLUE_DARKBLUE_BG;
}

ConsoleWindow Cursor::draw(ConsoleWindow window, Vector2 pos)
{
	window.setTextAtPoint(pos, "  ", Colour);
	return window;
}

Player::Player(string Marker)
{
	m_Marker = Marker;
}


TicTacToe::TicTacToe()
{
	m_Board = vector<TicTacToePiece>{
	TicTacToePiece(8,Vector2(0,0)),
	TicTacToePiece(1,Vector2(1,0)),
	TicTacToePiece(6,Vector2(2,0)),
	TicTacToePiece(3,Vector2(0,1)),
	TicTacToePiece(5,Vector2(1,1)),
	TicTacToePiece(7,Vector2(2,1)),
	TicTacToePiece(4,Vector2(0,2)),
	TicTacToePiece(9,Vector2(1,2)),
	TicTacToePiece(2,Vector2(2,2))
	};
	m_Board[0].setPos(Vector2(2, 2));
	m_Board[1].setPos(Vector2(6, 2));
	m_Board[2].setPos(Vector2(10, 2));
	m_Board[3].setPos(Vector2(2, 4));
	m_Board[4].setPos(Vector2(6, 4));
	m_Board[5].setPos(Vector2(10, 4));
	m_Board[6].setPos(Vector2(2, 6));
	m_Board[7].setPos(Vector2(6, 6));
	m_Board[8].setPos(Vector2(10, 6));
}

ConsoleWindow TicTacToe::window_draw_game(ConsoleWindow window, int windowWidth, int windowHeight)
{
	window = m_Background.draw_asset(window, Vector2(0));
	if (showCursor)
		window = m_Cursor.draw(window, atPos(m_Cursor.getPos()).getPos());
	window = draw_board(window);
	window = m_WinnerLabel.draw_ui(window);

	window = m_WinnerLabel_Player1.draw_ui(window);
	window = m_WinnerLabel_Player2.draw_ui(window);
	window = m_WinnerLabel_Drawn.draw_ui(window);

	if (!winner)
		GameControls();

	if (SYDEKeyCode::get_key('R')._CompareState(KEYDOWN))
	{
		for (int i = 0; i < m_Board.size(); i++)
		{
			m_Board[i].setMarker("--");
		}
		Player1.clearVals();
		Player2.clearVals();
		turns = 0;
		winner = false;
		m_WinnerLabel.setText("Game In Progress");
	}

	return window;
}

ConsoleWindow TicTacToe::draw_board(ConsoleWindow window)
{
	//DRAWING BOARD
	//PIECE ONE
	for (int i = 0; i < m_Board.size(); i++)
	{
		window.setTextAtPoint(m_Board[i].getPos(), m_Board[i].getMarker(), window.determineColourAtPoint(m_Board[i].getPos(), BLACK, true));
	}
	return window;
}

void TicTacToe::MarkerAtPos(Vector2 pos, Player& player)
{
	for (int i = 0; i < m_Board.size(); i++)
	{
		if (pos == m_Board[i].getBoardPos())
		{
			m_Board[i].setMarker(player.getMarker());
			player.AddValue(m_Board[i].getValue());
		}
	}
}

void TicTacToe::GameControls()
{
	if (SYDEKeyCode::get_key(VK_RIGHT)._CompareState(KEYDOWN))
	{
		showCursor = true;
		if (m_Cursor.getPos().getX() < 2)
		{
			m_Cursor.SetPos(Vector2(m_Cursor.getPos().getX() + 1, m_Cursor.getPos().getY()));
		}
	}
	if (SYDEKeyCode::get_key(VK_DOWN)._CompareState(KEYDOWN))
	{
		showCursor = true;
		if (m_Cursor.getPos().getY() < 2)
		{
			m_Cursor.SetPos(Vector2(m_Cursor.getPos().getX(), m_Cursor.getPos().getY() + 1));
		}
	}
	if (SYDEKeyCode::get_key(VK_LEFT)._CompareState(KEYDOWN))
	{
		showCursor = true;
		if (m_Cursor.getPos().getX() > 0)
		{
			m_Cursor.SetPos(Vector2(m_Cursor.getPos().getX() - 1, m_Cursor.getPos().getY()));
		}
	}
	if (SYDEKeyCode::get_key(VK_UP)._CompareState(KEYDOWN))
	{
		showCursor = true;
		if (m_Cursor.getPos().getY() > 0)
		{
			m_Cursor.SetPos(Vector2(m_Cursor.getPos().getX(), m_Cursor.getPos().getY() - 1));
		}
	}
	if (SYDEKeyCode::LEFT_CLICK_MOUSE._CompareState(KEYDOWN))
	{
		showCursor = false;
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
		showCursor = true;
		if (atPos(m_Cursor.getPos()).getMarker() == "--")
		{
			AddMarker(m_Cursor.getPos());
		}
	}
}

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

bool TicTacToe::CheckWinner(Player player)
{
	if (player.GetValues().size() < 3)
	{
		return false;
	}
	for (int i = 0; i < player.GetValues().size(); i++)
	{
		for (int j = 0; j < player.GetValues().size(); j++)
		{
			for (int k = 0; k < player.GetValues().size(); k++)
			{
				if (i != j && i != k && j != k)
				{
					if (player.GetValues()[i] + player.GetValues()[j] + player.GetValues()[k] == 15)
					{
						return true;
					}
				}
			}
		}
	}
	return false;
}
```

#### TicTacToeSYDE.cpp

```cpp
#include "pch.h"
#include <iostream>
#include <string>
#include <vector>
#include "SYDEstdafx.h"
#include "TicTacToe.h"
using namespace std;
using namespace Gdiplus;
//INITIALIZING VARIABLES
int windowWidth = 40;
const int windowHeight = 20;
Settings config("EngineFiles\\Settings\\configSettings.sc");
ConsoleWindow window(windowHeight);
Artwork artVars;
//OTHER ASSETS
AssetsClass astVars;
//DECLARE CUSTOM ASSETS HERE
COORD start = { (SHORT)0, (SHORT)0 };
static const HANDLE hOut = GetStdHandle(STD_OUTPUT_HANDLE);
static ULONG_PTR gdiplusToken;
static GdiplusStartupInput startupInput;


int main(int argc, char* argv[])
{
	GdiplusStartup(&gdiplusToken, &startupInput, 0);
	std::srand(std::time(nullptr));
	TicTacToe m_TicTacToeGame;
	SYDETIME deltaTime;
	LPCWSTR title = L"Tic Tac Toe";
	SetConsoleTitleW(title);
	deltaTime.initialise(std::chrono::high_resolution_clock::now());
	SYDEGamePlay::initialize_window(hOut, window);
	SYDEGamePlay::activate_bySplashscreen(astVars.get_electronic_chime_file_path(), start, hOut, window, windowWidth, windowHeight, artVars);

	SYDEKeyCode::KeyCodes_Optimized.push_back(SYDEKey(VK_RIGHT));
	SYDEKeyCode::KeyCodes_Optimized.push_back(SYDEKey(VK_LEFT));
	SYDEKeyCode::KeyCodes_Optimized.push_back(SYDEKey(VK_UP));
	SYDEKeyCode::KeyCodes_Optimized.push_back(SYDEKey(VK_DOWN));
	SYDEKeyCode::KeyCodes_Optimized.push_back(SYDEKey(VK_SPACE));
	SYDEKeyCode::KeyCodes_Optimized.push_back(SYDEKey('R'));

	SYDEGamePlay::EnableClicking(hOut);
	while (true)
	{
		window = SYDEGamePlay::play(&m_TicTacToeGame, start, hOut, window, windowWidth, windowHeight, deltaTime);
		window.writeConsoleOptimized();
	}
	system("cls");
	return NULL;
}
```
