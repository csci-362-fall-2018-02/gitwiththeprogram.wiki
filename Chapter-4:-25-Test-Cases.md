# Test Cases Implemented
We implemented the following 20 tests to go along with the 5 tests already produced:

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
18. Test the ability to undo text and then redo text (combination of u command and Ctrl-R command).
19. Test the ability to move up in Neovim text and delete text (combination k command and D command).
20. Test the ability to move down in Neovim text and delete text(combination of j, k, D command).
21. Test another way to move down in Neovim text and delete text(combination of + and D command).
22. Test another way to move up in Neovim text and delete text (combination of - and D command).
23. Test the ability to replace a char with another char (r command).
24. Test replace mode for text insertion (R command).
25. Test the repeat last change function (. command).

Together, these test Neovim's left-right motions (e.g. moving to beginning or end of a line in a file), up-down motions (e.g. moving to beginning or end of a file), text object motions (e.g. moving forward or backward a word), pattern searches, and ability to delete/replace/undo text.