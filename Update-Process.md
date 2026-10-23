 




 

When updating you want to hold on to a few parts of the old installation:

* Your database
* And any modes from the parameters.py file that you have modified.

Here is a procedure that I think works quite well, it is a subset of your initial install

* Rename the directory where stuff is installed or move it in its entirety to a new location ( this takes almost 0 time if you do it on the same drive )

* Download the zip file from the repo:

        russ-hensel/stuffdb: A desktop gui system using qt to track all sorts of "stuff"
        >>Url   https://github.com/russ-hensel/stuffdb

* Unzip -- Move to where you had it before.  The app needs to run from a directory named ..../stuffdb  change the name to that if your unzip gives you a different name.

* Copy or move you database across put it in the same place relative to /stuffdb as it was before.

* With a file editor copy any mode_..... methods you have altered in parameters.py, do edit/copy/move other modes, they may have updates that will break the parameters.py.  Do not mess with mode_default() unless you want to solve your own problems.

* Editing parameters.py make sure that choose_mode method is calling you preferred mode.

The new system should run now.

This process may change in the future if the database schema changes
See:

        Schema Updates · russ-hensel/stuffdb Wiki
        >>Url   https://github.com/russ-hensel/stuffdb/wiki/Schema-Updates








* [[Schema Updates]]