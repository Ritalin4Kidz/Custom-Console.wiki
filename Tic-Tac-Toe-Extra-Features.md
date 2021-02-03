## Tic Tac Toe Extra
Note: Complete the regular tutorial first

### Step 8 - Backgrounds

In an earlier step, I mentioned a better way to draw the background, we can do this using CustomAsset. Add this to the TicTacToe class
```
AssetsClass astVars;
CustomAsset m_Background = CustomAsset(40, 20, astVars.get_bmp_as_direct_colour_class_array(L"EngineFiles\\Bitmaps\\Background.bmp", 20, 20));
```

Now we need to create a background.bmp to use here. In any paint software, create a 20x20 grid and fill it with a colour that has the RGB values of (204,204,204). Save this to the Bitmaps folder as Background.bmp.

Replace the background drawing code in window_draw_game with
```
window = m_Background.draw_asset(window, Vector2(0));
```



### Step 9 - Keeping A Win Tally

### Step 10 - Click Controls