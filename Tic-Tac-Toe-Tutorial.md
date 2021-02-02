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

