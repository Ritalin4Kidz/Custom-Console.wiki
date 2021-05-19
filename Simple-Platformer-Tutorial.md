# SYDE PLATFORMER TUTORIAL

Note: Made using SYDE Engine v1.2.8.0

***

## Step 1 - Setting Up The Environment

Create a new C++ console project called SYDEPlatformerDemo

![Create](https://github.com/Ritalin4Kidz/Custom-Console/blob/master/Wiki_Images/TicTacToe/TicTacToeSYDE.PNG)

Extract The EngineFiles, lib & include folders into the project directory

![Extract](https://github.com/Ritalin4Kidz/Custom-Console/blob/master/Wiki_Images/TicTacToe/Extract.PNG)

Make sure the target platform toolset is v141. Add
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

Change your SYDEPlatformerDemo.cpp to contain the following code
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
This will be the basis that our Platformer game will be based on, and neccessary values for most games you will create in the SYDE Engine

## Step 2 - Creating The Main Class

Create SYDEPlatformer.h & SYDEPlatformer.cpp files into your project. Inside SYDEPlatformer.h add
```cpp
#pragma once
#include "SYDEstdafx.h"
#include "SYDEScreenshot.h"
#include "SYDEEngineAssets.h"
#include "SYDEEngineUI.h"
#include "SYDEFileDefaults.h"
#include "Vector2.h"

enum GameStateSYDE
{
	MainLevel_STATE,
	MainMenu_STATE,
	LevelSelect_STATE,
	Win_STATE
};

class SYDEPlatformer : public SYDEWindowGame {
public:
	SYDEPlatformer() { init(); }
	virtual ~SYDEPlatformer() {}
	void init();

	ConsoleWindow window_draw_game(ConsoleWindow window, int windowWidth, int windowHeight) override;
private:
	Vector2 PlayerPos = Vector2(2, 3);
};
```

And create template declarations for the functions.

## Step 3 -
