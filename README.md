# learning-python
these are some mini projects I am doing to get more comfortable with learning and understanding python and actually building projects from scratch and not from starter code

# Solar System Quiz
This is a simple 8-question quiz that determines whether the user can name each of the planets in order of how close they are to the sun.

<img width="348" height="374" alt="Screenshot 2026-11-21 193621" src="https://github.com/user-attachments/assets/5d357615-ad06-4f4c-a0b3-d17b23f376f6" />

thats how it looks once completed

**Dependencies**:
Python 3.x must be installed to run the program.
No additional libraries or packages are required because the game only uses built-in Python functions.
Compatible with Windows, macOS, and Linux.
A terminal or command prompt is needed to run the game.

**Installing**:
(I think this should work or if not just use the demo link)
**Executing Program**:
Open your terminal or command prompt
Go to the folder containing quiz_game.py
Run command:
- python quiz_game.py
If that command doesn't work, try:
- python3 quiz_game.py

When the program starts you should see a welcome message.
You can type whether or not you want to take the quiz.
Then answer all eight questions by entering the names of the planets in order of their distance from the Sun.
Your score will update after each correct answer.
At the end of the quiz, your final score will be shown out of 8.
You can choose to play again or exit the program.

**Help**:
Make sure Python 3 is installed if the program does not run.
Check that you are running the command from the correct folder containing quiz_game.py.
If the python command doesn't work maybe try using python3 instead.
Please make sure your answers are spelled correctly. The game should ignore capitalization, so answers like MERCURY, Mercury, and mercury should all be accepted.
If you have any other issues then check that your Python installation is working correctly.

**What I learned**:
I learned how to manage variables to track cumulative scores, using .lower() so the user doesn't get marked wrong for their capitalization, and type casting integers into strings (str()) so it comes out looking clean in the terminal when the print statement gets outputted
Future Improvements:
- adding a play again loop so users don't have to restart the script manually
- I want to learn to randomize the question order
