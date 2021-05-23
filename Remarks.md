### General notes
There are some notes a user might wish to know, which aren't obvious from the description on wiki / from the code. The [issue 23](https://gitlab.mff.cuni.cz/teaching/nprg041/2020-21/zavoral/ruman/-/issues/23) lists exactly those notes.

### Alternative implementation
The way this project implements the bank application functionality is by far not the only way. 

The graphical user interface could have been done using other frameworks / libraries, most notably [Qt](https://www.qt.io/). However Qt lives on it's own much more than wxWidgets, so in order to keep the project as much C++ as possible, it was a better choice.

C++ has it's own network communication library `socket`. As this project was very little about network communication and more about high level functionality, it seemed as a better idea to go for Boost.ASIO, which offers a simple way of conducting network communication (both synchronously and asynchronously).

This project was originally supposed to use MySQL as database. However the amount of work needed for setup of MySQL database and associated C++ library was disproportionate to the size of the project, SQLite provides a very simple way to manage database, so after some time I decided to switch.

As for sending the emails, I wasn't able to find a reasonable alternative to libcurl.

### What is missing
Not everything was implemented fully and exactly as was stated in the task specification. Here we list these things:
- no message box informing user that the issued action was successful is shown
- there is no way to remove account / standing order / direct debit
- only single direct debit or standing order can be set for each user
- passwords are stored as plaintext in database
