## SYDE Engine Tutorial

This is a step-by-step guide to getting a Tic Tac Toe game running in SYDE Engine v1.2.2.0

### Step 1 - Getting The Environment Set Up

Create a new C++ console project called TicTacToeSYDE

Extract The EngineFiles, lib & include folders into the project directory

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

Don't forget to add #include "TicTacToe.h" or else this won't run

### Step 3 - Creating A Tic Tac Toe Game