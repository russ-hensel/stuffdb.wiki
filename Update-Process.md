 
When updating you want to hold on to a few parts of the old installation:

* Your database or databases 
* And any modes from the parameters.py file that you have modified.
* Any special files of your own you keep with the app as in your_id_utils 

Here is a procedure that I think works quite well, it is a subset of your initial install

* Rename the directory where stuff is installed easiest ( or move it in its entirety to a new location ( this takes almost 0 time if you do it on the same drive ) )

* Download the zip file from the repo:

        russ-hensel/stuffdb: A desktop gui system using qt to track all sorts of "stuff"
        >>Url   https://github.com/russ-hensel/stuffdb

* Unzip -- Move to where you had it before.  The app needs to run from a directory named ..../stuffdb  change the name to that if your unzip gives you a different name, which it normally does 

* Next few operations can be done with a copy or a move, a copy is safer if you mess up

* Copy your database/databases and put it/them in the same place relative to /stuffdb as it/they was/were before.

* If you are keeping other files of your own, hopefully only in a subdirectory, copy then as well.
* With a file editor copy any mode_..... methods you have altered or added in parameters.py, to the new parameters file.  Do not alter modes, they may have updates that will break the parameters.py.  Especially do not mess with mode_default() unless you want to solve your own problems.

* Editing the new parameters.py make sure that choose_mode method is calling you preferred mode.

The new system should run now.

Later when you are **sure** everything is fine and dandy  you can delete the old system and is data.

This process may change in the future if the database schema changes
See:


* [[Schema Updates]]