## SYDE Engine Tutorial

This is a step-by-step guide to getting a Tic Tac Toe game running in SYDE Engine v1.2.2.0

### Step 1 - Getting The Environment Set Up

Create a new C++ console project called TicTacToeSYDE

![Create](https://github.com/Ritalin4Kidz/Custom-Console/blob/master/Wiki_Images/TicTacToe/TicTacToeSYDE.PNG)

Extract The EngineFiles, lib & include folders into the project directory

![Extract](https://github.com/Ritalin4Kidz/Custom-Console/blob/master/Wiki_Images/TicTacToe/Extract.PNG)

Add
```
$(ProjectDir)\include\;%(AdditionalIncludeDirectories)
```

To the additional include directories

Add
```
$(ProjectDir)\lib\;%(AdditionalLibraryDirectories)
```

To the additional library directories

Add
```
SYDEEngine.lib (SYDEEngine_Debug.lib for debug)
Winmm.lib
```

To the additional dependencies

Add
```
_CRT_SECURE_NO_WARNINGS
```

To the Preprocessor Defintions

Change your TicTacToeSYDE.cpp to contain the following code
```cpp
#include "pch.h"
#include <iostream>
#include <string>
#include <vector>
#include "SYDEstdafx.h"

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
}
```
This will be the basis that our TicTacToe game will be based on, and neccessary values for most games you will create in the SYDE Engine

### Step 2 - Creating The Scene

Create a TicTacToe.h & TicTacToe.cpp, add these includes to the header file

```cpp
#include <iostream>
#include <string>
#include <vector>
#include <math.h>
#include "SYDEstdafx.h"
```

SYDEstdafx.h is the master SYDE header, which contains every class in the engine

Add this to the TicTacToe.h file

```cpp
class TicTacToe : public SYDEWindowGame {
public:
	TicTacToe();
	virtual ~TicTacToe() {}

	ConsoleWindow window_draw_game(ConsoleWindow window, int windowWidth, int windowHeight) override;

private:

};
```

This class inherits from SYDEWindowGame, which in a sense is the main scene class. Create a declaration for the constructor & window_draw_game inside TicTacToe.cpp. Inside the window_draw_game function, add this code
```cpp
for (int i = 0; i < windowHeight; i++)
{
	for (int ii = 0; ii < windowWidth; ii++)
	{
		window.setTextAtPoint(Vector2(ii, i), " ", LIGHTGREY_LIGHTGREY_BG);
	}
}
return window;
```

This is very hardcoded atm, but don't worry, we'll fix this up with a better way later. Now we need to call up this class and actually draw the scene when we run the program.
Inside the main cpp, add this to the main function
```cpp
std::srand(std::time(nullptr));
TicTacToe m_TicTacToeGame;
SYDETIME deltaTime;
deltaTime.initialise(std::chrono::high_resolution_clock::now());
SYDEGamePlay::initialize_window(hOut, window);
SYDEGamePlay::activate_bySplashscreen(astVars.get_electronic_chime_file_path(), start, hOut, window, windowWidth, windowHeight, artVars);

while (true)
{
        window = SYDEGamePlay::play(&m_TicTacToeGame, start, hOut, window, windowWidth, windowHeight, deltaTime);
	window.writeConsoleOptimized();
}
system("cls");
return NULL;
```

We initialize the deltaTime values & the window variables before we call up the SYDEGamePlay::play function. There are a lot of other variables & functions we can call to clean up our window, but we can leave that until later.

Don't forget to add #include "TicTacToe.h" or else this won't run. When we do run it, it should look like this

![FirstProgram](https://github.com/Ritalin4Kidz/Custom-Console/blob/master/Wiki_Images/TicTacToe/FirstProgram.PNG)

### Step 3 - Creating A Tic Tac Toe Game

This step we can rush through, as this goes into the logic of TicTacToe itself, which we can worry about later.

Add these classes to your TicTacToe.h

#### TicTacToePiece

```cpp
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

```

#### Player

```cpp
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
```

#### Cursor

```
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
```

And add these to your TicTacToe.cpp

```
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
```

### Step 4 - Drawing The Board Onto The Window

Inside your TicTacToe class, create this function underneath window_draw_game
```cpp
ConsoleWindow draw_board(ConsoleWindow window);
```

add this private variable
```cpp
vector<TicTacToePiece> m_Board;
```

and add this to the TicTacToe constructor
```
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
```

Our setup for the board is based off this puzzle, where each 3 in a row is equal to 15.
```
	|8|1|6|
	|3|5|7|
	|4|9|2|
```

This will be the basis for winning this game

#### draw_board Function

Create a declaration for the draw_board function. Our first step in this function is to draw all 9 pieces of the board onto the window
```
for (int i = 0; i < m_Board.size(); i++)
{
	window.setTextAtPoint(m_Board[i].getPos(), m_Board[i].getMarker(), window.determineColourAtPoint(m_Board[i].getPos(), BLACK, true));
}
```

Each board piece should default as a marker of "--". So when we add this function to the window_draw_game

```cpp
ConsoleWindow TicTacToe::window_draw_game(ConsoleWindow window, int windowWidth, int windowHeight)
{
	for (int i = 0; i < windowHeight; i++)
	{
		for (int ii = 0; ii < windowWidth; ii++)
		{
			window.setTextAtPoint(Vector2(ii, i), " ", LIGHTGREY_LIGHTGREY_BG);
		}
	}
	window = draw_board(window);
	return window;
}
```

Our window should look like this when we run it

![SecondProgram](https://github.com/Ritalin4Kidz/Custom-Console/blob/master/Wiki_Images/TicTacToe/SecondProgram.PNG)

Note: if you want some cool borders around your board, add this code to your draw_board func
```
if (true)
{
	for (int i = 0; i < m_Board.size(); i++)
	{
		if (m_Board[i].getBoardPos().getX() < 2)
			window.setTextAtPoint(Vector2(m_Board[i].getPos().getX() + 2, m_Board[i].getPos().getY()), "  ", BLACK);
	}
	for (int i = 2; i < 11; i++)
	{
		window.setTextAtPoint(Vector2(i, 3), "  ", BLACK);
		window.setTextAtPoint(Vector2(i, 5), "  ", BLACK);
	}
}
```

### Step 5 - Interaction

Add these variables into your TicTacToe class

```
Player Player1 = Player("><");
Player Player2 = Player("()");
bool Player1Turn = true;
```

and add this before the main loop in TicTacToeSYDE.cpp
```
SYDEKeyCode::KeyCodes_Optimized.push_back(SYDEKey(VK_RIGHT));
SYDEKeyCode::KeyCodes_Optimized.push_back(SYDEKey(VK_LEFT));
SYDEKeyCode::KeyCodes_Optimized.push_back(SYDEKey(VK_UP));
SYDEKeyCode::KeyCodes_Optimized.push_back(SYDEKey(VK_DOWN));
SYDEKeyCode::KeyCodes_Optimized.push_back(SYDEKey(VK_SPACE));
```

Declaring these values will allow us to get these Key states back in the TicTacToe game.

Now let's add that Cursor class to the game as well, as we can use that for selecting which space to click on, inside the TicTacToe class add
```cpp
TicTacToePiece atPos(Vector2 pos); //public function
Cursor m_Cursor; //private variable
```

Our atPos function will be really simple, we will go through the board to see if there is a piece at the location, and return it.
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
}
```

Since the game will be hardcoded to make sure a piece will always be returned, we don't need to worry about a default return here, however feel free to add one.

add this underneath the call to draw_board in window_draw_game
```
window = m_Cursor.draw(window, atPos(m_Cursor.getPos()).getPos());
```

Our window should look like this when we run it

![ThirdProgram](https://github.com/Ritalin4Kidz/Custom-Console/blob/master/Wiki_Images/TicTacToe/ThirdProgram.PNG)

You'll see that the cursor will completely overwrite the marker, since the marker is written with a transparent bg, you can fix this by moving the cursor draw before the draw_board call

```cpp
ConsoleWindow TicTacToe::window_draw_game(ConsoleWindow window, int windowWidth, int windowHeight)
{
	for (int i = 0; i < windowHeight; i++)
	{
		for (int ii = 0; ii < windowWidth; ii++)
		{
			window.setTextAtPoint(Vector2(ii, i), " ", LIGHTGREY_LIGHTGREY_BG);
		}
	}
	window = m_Cursor.draw(window, atPos(m_Cursor.getPos()).getPos());
	window = draw_board(window);

	return window;
}
```

Create this function inside the TicTacToe class
```
void MarkerAtPos(Vector2 pos, Player &player);
```

We will use this function to draw an 'X' or 'O' marker onto the board. We loop through the board to find the position we are looking for, then apply the marker onto it

```cpp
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
```

and now finally for the interaction, add this to the window_draw_game function just before the window return
```cpp
if (SYDEKeyCode::get_key(VK_RIGHT)._CompareState(KEYDOWN))
{
	if (m_Cursor.getPos().getX() < 2)
	{
		m_Cursor.SetPos(Vector2(m_Cursor.getPos().getX() + 1, m_Cursor.getPos().getY()));
	}
}
if (SYDEKeyCode::get_key(VK_DOWN)._CompareState(KEYDOWN))
{
	if (m_Cursor.getPos().getY() < 2)
	{
		m_Cursor.SetPos(Vector2(m_Cursor.getPos().getX(), m_Cursor.getPos().getY() + 1));
	}
}
if (SYDEKeyCode::get_key(VK_LEFT)._CompareState(KEYDOWN))
{
	if (m_Cursor.getPos().getX() > 0)
	{
		m_Cursor.SetPos(Vector2(m_Cursor.getPos().getX() - 1, m_Cursor.getPos().getY()));
	}
}
if (SYDEKeyCode::get_key(VK_UP)._CompareState(KEYDOWN))
{
	if (m_Cursor.getPos().getY() > 0)
	{
		m_Cursor.SetPos(Vector2(m_Cursor.getPos().getX(), m_Cursor.getPos().getY() - 1));
	}
}
if (SYDEKeyCode::get_key(VK_SPACE)._CompareState(KEYDOWN))
{
	if (atPos(m_Cursor.getPos()).getMarker() == "--")
	{
		if (Player1Turn)
		{
			MarkerAtPos(m_Cursor.getPos(), Player1);
		}
		else {
			MarkerAtPos(m_Cursor.getPos(), Player2);
		}
		Player1Turn = !Player1Turn;
	}
}
```

Here we are grabbing the keystate of the arrow keys + space for our controls. Once the KEYDOWN state is active, we can use the arrow keys to navigate through our board, and the space key to add a marker if it already doesn't exist there yet.

Our window should look like this when we run it and have a play around

![FourthProgram](https://github.com/Ritalin4Kidz/Custom-Console/blob/master/Wiki_Images/TicTacToe/FourthProgram.PNG)

### Step 6 - Add A Win State

Add these to the TicTacToe class
```cpp
bool CheckWinner(Player player); //public function
bool winner = false; //private value
```

and add this code to the CheckWinner Function

```cpp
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

You might have noticed in our MarkerAtPos function we added the Tile to the player value, this is so we can loop through all the values the player has, to check if 3 different values == 15. Due to how the board is set up, if the player can make 15, it's safe to assume they've won the game.

Add these values to the TicTacToe class
```
SYDELabel m_WinnerLabel = SYDELabel("Game In Progress", Vector2(0, 19), Vector2(20, 1), BLACK, true);
int turns = 0;
```

A SYDELabel is a textbox that we can display, here it'll be in the bottom left of the screen. Add
```
window = m_WinnerLabel.draw_ui(window);
```

Underneath the draw_board call in window_draw_game. Create the function
```cpp
void GameControls();

void TicTacToe::GameControls()
{
	if (SYDEKeyCode::get_key(VK_RIGHT)._CompareState(KEYDOWN))
	{
		if (m_Cursor.getPos().getX() < 2)
		{
			m_Cursor.SetPos(Vector2(m_Cursor.getPos().getX() + 1, m_Cursor.getPos().getY()));
		}
	}
	if (SYDEKeyCode::get_key(VK_DOWN)._CompareState(KEYDOWN))
	{
		if (m_Cursor.getPos().getY() < 2)
		{
			m_Cursor.SetPos(Vector2(m_Cursor.getPos().getX(), m_Cursor.getPos().getY() + 1));
		}
	}
	if (SYDEKeyCode::get_key(VK_LEFT)._CompareState(KEYDOWN))
	{
		if (m_Cursor.getPos().getX() > 0)
		{
			m_Cursor.SetPos(Vector2(m_Cursor.getPos().getX() - 1, m_Cursor.getPos().getY()));
		}
	}
	if (SYDEKeyCode::get_key(VK_UP)._CompareState(KEYDOWN))
	{
		if (m_Cursor.getPos().getY() > 0)
		{
			m_Cursor.SetPos(Vector2(m_Cursor.getPos().getX(), m_Cursor.getPos().getY() - 1));
		}
	}
	if (SYDEKeyCode::get_key(VK_SPACE)._CompareState(KEYDOWN))
	{
		if (atPos(m_Cursor.getPos()).getMarker() == "--")
		{
			if (Player1Turn)
			{
				MarkerAtPos(m_Cursor.getPos(), Player1);
			}
			else {
				MarkerAtPos(m_Cursor.getPos(), Player2);
			}
			//CHECK FOR WINNER
			if (CheckWinner(Player1))
			{
				winner = true;
				m_WinnerLabel.setText("Player 1 Wins");
			}
			if (CheckWinner(Player2))
			{
				winner = true;
				m_WinnerLabel.setText("Player 2 Wins");
			}
			turns++;
			if (turns > 8)
			{
				m_WinnerLabel.setText("Game Is Drawn");
			}
			Player1Turn = !Player1Turn;
		}
	}
}
```

and change window_draw_game's function to
```cpp
ConsoleWindow TicTacToe::window_draw_game(ConsoleWindow window, int windowWidth, int windowHeight)
{
	for (int i = 0; i < windowHeight; i++)
	{
		for (int ii = 0; ii < windowWidth; ii++)
		{
			window.setTextAtPoint(Vector2(ii, i), " ", LIGHTGREY_LIGHTGREY_BG);
		}
	}
	window = m_Cursor.draw(window, atPos(m_Cursor.getPos()).getPos());
	window = draw_board(window);
	window = m_WinnerLabel.draw_ui(window);

	if (!winner)
		GameControls();

	return window;
}
``` 

Now if we run the game and win it, it should look like this

![FifthProgram](https://github.com/Ritalin4Kidz/Custom-Console/blob/master/Wiki_Images/TicTacToe/FifthProgram.PNG)

### Step 7 - Tidying Up

The game is now working, however the game is unplayable after it's beaten or a draw, so let's add a button to reset the game. Add this to the TicTacToeSYDE.cpp main loop

```
SYDEKeyCode::KeyCodes_Optimized.push_back(SYDEKey('R'));
```

and simply add this before the return in window_draw_game
```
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
```

Congratulations, you now have a working TicTacToe game, at this point your code should look like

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

	TicTacToePiece atPos(Vector2 pos);
	bool CheckWinner(Player player);

private:
	Cursor m_Cursor;
	vector<TicTacToePiece> m_Board;
	Player Player1 = Player("><");
	Player Player2 = Player("()");
	bool Player1Turn = true;
	bool winner = false;
	SYDELabel m_WinnerLabel = SYDELabel("Game In Progress", Vector2(0, 19), Vector2(20, 1), BLACK, true);
	int turns = 0;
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
	for (int i = 0; i < windowHeight; i++)
	{
		for (int ii = 0; ii < windowWidth; ii++)
		{
			window.setTextAtPoint(Vector2(ii, i), " ", LIGHTGREY_LIGHTGREY_BG);
		}
	}
	window = m_Cursor.draw(window, atPos(m_Cursor.getPos()).getPos());
	window = draw_board(window);
	window = m_WinnerLabel.draw_ui(window);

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
	////FILLING BLANKS
	if (false)
	{
		for (int i = 0; i < m_Board.size(); i++)
		{
			if (m_Board[i].getBoardPos().getX() < 2)
				window.setTextAtPoint(Vector2(m_Board[i].getPos().getX() + 2, m_Board[i].getPos().getY()), "  ", BLACK);
		}
		for (int i = 2; i < 11; i++)
		{
			window.setTextAtPoint(Vector2(i, 3), "  ", BLACK);
			window.setTextAtPoint(Vector2(i, 5), "  ", BLACK);
		}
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
		if (m_Cursor.getPos().getX() < 2)
		{
			m_Cursor.SetPos(Vector2(m_Cursor.getPos().getX() + 1, m_Cursor.getPos().getY()));
		}
	}
	if (SYDEKeyCode::get_key(VK_DOWN)._CompareState(KEYDOWN))
	{
		if (m_Cursor.getPos().getY() < 2)
		{
			m_Cursor.SetPos(Vector2(m_Cursor.getPos().getX(), m_Cursor.getPos().getY() + 1));
		}
	}
	if (SYDEKeyCode::get_key(VK_LEFT)._CompareState(KEYDOWN))
	{
		if (m_Cursor.getPos().getX() > 0)
		{
			m_Cursor.SetPos(Vector2(m_Cursor.getPos().getX() - 1, m_Cursor.getPos().getY()));
		}
	}
	if (SYDEKeyCode::get_key(VK_UP)._CompareState(KEYDOWN))
	{
		if (m_Cursor.getPos().getY() > 0)
		{
			m_Cursor.SetPos(Vector2(m_Cursor.getPos().getX(), m_Cursor.getPos().getY() - 1));
		}
	}
	if (SYDEKeyCode::get_key(VK_SPACE)._CompareState(KEYDOWN))
	{
		if (atPos(m_Cursor.getPos()).getMarker() == "--")
		{
			if (Player1Turn)
			{
				MarkerAtPos(m_Cursor.getPos(), Player1);
			}
			else {
				MarkerAtPos(m_Cursor.getPos(), Player2);
			}
			//CHECK FOR WINNER
			if (CheckWinner(Player1))
			{
				winner = true;
				m_WinnerLabel.setText("Player 1 Wins");
			}
			if (CheckWinner(Player2))
			{
				winner = true;
				m_WinnerLabel.setText("Player 2 Wins");
			}
			turns++;
			if (turns > 8)
			{
				m_WinnerLabel.setText("Game Is Drawn");
			}
			Player1Turn = !Player1Turn;
		}
	}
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
	std::srand(std::time(nullptr));
	TicTacToe m_TicTacToeGame;
	SYDETIME deltaTime;
	deltaTime.initialise(std::chrono::high_resolution_clock::now());
	SYDEGamePlay::initialize_window(hOut, window);
	SYDEGamePlay::activate_bySplashscreen(astVars.get_electronic_chime_file_path(), start, hOut, window, windowWidth, windowHeight, artVars);

	SYDEKeyCode::KeyCodes_Optimized.push_back(SYDEKey(VK_RIGHT));
	SYDEKeyCode::KeyCodes_Optimized.push_back(SYDEKey(VK_LEFT));
	SYDEKeyCode::KeyCodes_Optimized.push_back(SYDEKey(VK_UP));
	SYDEKeyCode::KeyCodes_Optimized.push_back(SYDEKey(VK_DOWN));
	SYDEKeyCode::KeyCodes_Optimized.push_back(SYDEKey(VK_SPACE));
	SYDEKeyCode::KeyCodes_Optimized.push_back(SYDEKey('R'));

	while (true)
	{
		window = SYDEGamePlay::play(&m_TicTacToeGame, start, hOut, window, windowWidth, windowHeight, deltaTime);
		window.writeConsoleOptimized();
	}
	system("cls");
	return NULL;
}
```

### Step 8 - Extra Features