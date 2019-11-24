The main loop for the program.

`setup()`: Run once.
- Load images
- Setting up the screen resolution.

`draw()`: Runs at 60FPS.
What `draw()` outputs on screen is controlled by [states](https://github.com/AzzaDeveloper/prosu/wiki/c_states).
- Selection: [s_selection](https://github.com/AzzaDeveloper/prosu/wiki/s_selection) draws the song selection screen.
- Playing: [s_standard](https://github.com/AzzaDeveloper/prosu/wiki/s_standard) draws the standard osu! mode playing screen.
- Error: Fill the error message on the screen.
- Testing: Ignored. Used for drawing temporary things.