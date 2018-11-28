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
  
4) ~/Desktop/neovim/src/nvim/tui/tui.c  

for (size_t ms = 0; ms **<=** 100 && !tui_is_stopped(ui);) {  
    ms += (loop_poll_events(&tui_loop, 20) ? 20 : 1);  
  }  
Changed < to <=  

Should go for an extra loop, means the startup will be longer by 1ms.  
I don't think this will effect our test cases, will be interesting to see results.
  
5)~/Desktop/neovim/src/nvim/tui/tui.c

int attr = ui->rgb ? attrs.rgb_ae_attr : attrs.cterm_ae_attr;  
  bool bold = attr & HL_ITALIC;  
  bool italic = attr & HL_BOLD;  

Switched the HL_ITALIC and HL_BOLD  

I don't think this will effect our test cases, will be interesting to see results. It will depend on if the bash script accounts for bold and italics when comparing two files.  

Expected Results of test cases due to faults:
I expect the results of the test cases to be impacted greatly, mostly because of the first and second fault injection. 

Results in test cases:
Fault 1: All test cases passed, the fault caused no change.   
Fault 2: All test cases passed, the fault caused no change.  
Fault 3: All test cases passed, the fault caused no change.   
Fault 4: All test cases passed, the fault caused no change.  
Fault 5: All test cases passed, the fault caused no change.  


