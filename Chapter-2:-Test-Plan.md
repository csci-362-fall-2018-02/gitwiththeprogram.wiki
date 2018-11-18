## Testing process
Our framework will add to the functional tests already in place for testing the functionality of the neovim commands.

## Requirements traceability
Commands are key features in neovim’s function, and if they operate as intended then the requirements are met.

## Tested items
Neovim commands 

## Testing schedule
* October 15th - November 9th (3rd deliverable): develop test code;
Automated testing framework
* November 9th - November 19th (4th deliverable):
Create 25 test cases; run automated testing
* November 19th-November 25th (5th deliverable):
Design and inject 5 faults; exercise framework and analyze results 

## Test recording procedures
Redirect test results to text file.

## Hardware and software requirements
Linux system required.

## Constraints
There are a mere four of us in a group for a large number of issues, we may not be able to touch on the more detailed issues.

## System tests
1. Test ability to write and save a new file (:wq command).
2. Test ability to append to an existing file (:o command).
3. Test ability to open a file, enter text, and close without saving (:q! command).
4. Test ability to delete a character (x command).
5. Test ability to undo changes to the last line (u command).
6. Test ability to move cursor to beginning of file (gg command).
7. Test ability to move cursor to end of line ($ command).
8. Test ability to move cursor to end of a word (e command).
9. Test ability to move cursor to beginning of a word (b command).
10. Test ability to move cursor to end of file (G command).
11. Test ability to find the first instance of a pattern in text (/ command).
12. Test ability to find the first instance of a pattern in text (2/ command).
13. Test ability to find the last instance of a pattern in text (? command).
14. Test ability to find the second-to-last instance of a pattern in text (2? command).
15. Test ability to move through found instances of a pattern in text (n command).
16. Test another way to have the ability to delete character (X command).  
17. Test ability to delete an entire line (D command).   
18. Test the ability to undo text and then redo text (combination of u command and ctrl-R command).  
19. Test the ability to move up in neovim text and delete text (combination k command and D command).  
20. Test the ability to move down in neovim text and delete text(combination of j, k, D command).    
21. Test another way to move down in neovim text and delete text(combination of + and D command).  
22. Test another way to move up in neovim text and delete text (combination of - and D command).  
23. Test the ability to replace a char with another char (r command).  
24. Test replace mode for text insertion (R command).  
25. Test the repeat last change function (. command).  