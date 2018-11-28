# Inject 5 faults into the Neovim code.

Documented below where the faults are and what was changed:

1) ~/Desktop/neovim/src/nvim/tui/input.c    
if (button **!=** 0 || (ev != TERMKEY_MOUSE_PRESS && ev != TERMKEY_MOUSE_DRAG  
                      && ev != TERMKEY_MOUSE_RELEASE)) {  
    return;  
  }    
changed '==0' to '!=0     
  
I think this change will cause the mouse to not response correctly.  

2) ~/Desktop/neovim/src/nvim/tui/input.c  
row**++**; col--;  // Termkey uses 1-based coordinates  
changed -- to ++    
  
I assume this will make the coordinates of where the cursor is go up instead of down, or the opposite of what it's suppose to do.  
  
3) ~/Desktop/neovim/src/nvim/tui/input.c  
if (button == **2**) {  
    len += (size_t)snprintf(buf + len, sizeof(buf) - len, "Left");  
  } else if (button == **1**) {  
    len += (size_t)snprintf(buf + len, sizeof(buf) - len, "Middle");  
  } else if (button == 3) {  
    len += (size_t)snprintf(buf + len, sizeof(buf) - len, "Right");  
  }     
Switched 1 and 2  
  
I predict that this will cause the buttons to choose the wrong direction. I switched the 1 and 2, so it will go the opposite directions than planned.  
  
4)

5)

Expected Results of test cases due to faults:

Results in test cases:

