Inject 5 faults into the Neovim code.

Documented below where the faults are and what was changed:

1) ~/Desktop/neovim/src/nvim/tui
if (button **!=** 0 || (ev != TERMKEY_MOUSE_PRESS && ev != TERMKEY_MOUSE_DRAG
                      && ev != TERMKEY_MOUSE_RELEASE)) {
    return;
  }
changed '==0' to '!=0 

I think this change will cause the mouse to not response correctly.

2) ~/Desktop/neovim/src/nvim/tui
row**++**; col--;  // Termkey uses 1-based coordinates
changed -- to ++

I assume this will make the coordinates of where the cursor is go up instead of down, or the opposite of what it's suppose to do.

3)

4)

5)

Expected Results of test cases due to faults:

Results in test cases:

