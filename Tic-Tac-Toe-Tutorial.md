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
	std::srand(std::time(nullptr));

	while (true)
	{

	}
	system("cls");
	return NULL;
}
```
This will be the basis that our TicTacToe game will be based on, and neccessary values for most games you will create in the SYDE Engine

### Step 2 - Creating The Scene