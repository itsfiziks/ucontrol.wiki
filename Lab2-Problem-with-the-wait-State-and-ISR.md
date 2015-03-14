
Problem: We had a problem with a wait state, where inside the wait state it would keep reassigning curr = wait; 
so sometimes if the ISR was called before at the beginning of the state it would cause problems, because the 
ISR would change curr to press_debounce and then upon exiting the ISR back to the wait state it would change 
curr back to wait, causing us to randomly get stuck depending on exactly when the ISR got called.

Solution: To fix that problem, all we had to do was remove that line in the wait state since it was 
making all the problems and making our code fails every time that we run it and also in debug mode. After 
erasing this line everything works correctly.