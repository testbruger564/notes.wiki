# Welcome to the notes wiki!

### Makes notes globally available for current user.

`$ vi .bashrc`

_Add the following lines to the .bashrc file. Change from command mode to insert mode by pressing i_

`export PATH=~/notes:$PATH`

`alias notes='notes.py'`

_Save and exit the file by pressing ESC followed by :wq_

### Makes notes globally available for all users.

`$ sudo cp notes/notes.py /usr/local/bin/`