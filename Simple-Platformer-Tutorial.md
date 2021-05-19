# SYDE PLATFORMER TUTORIAL

Note: Made using SYDE Engine v1.2.8.0

***

## Step 1 - Setting Up The Environment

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
