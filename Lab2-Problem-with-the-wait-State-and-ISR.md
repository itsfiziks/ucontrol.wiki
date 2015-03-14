
Problem: We had a problem with a wait state, where inside the wait state it would keep reassigning curr = wait; 
so sometimes if the ISR was called before at the beginning of the state it would cause problems, because the 
ISR would change curr to press_debounce and then upon exiting the ISR back to the wait state it would change 
curr back to wait, causing us to randomly get stuck depending on exactly when the ISR got called.

Solution: To fix that problem, all we had to do was remove that line in the wait state since it was 
making all the problems and making our code fails every time that we run it and also in debug mode. After 
erasing this line everything works correctly and we realized that having this line was not necessary and 
that this line was just tricking our code giving us a hard time making us change other things that were right.
So, our teams wants to give an advice to other teams, please be careful with extra lines that doesn't have any contribution to the program and that can trick your code.