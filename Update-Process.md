The process is documented in the application see

    >>Search StuffDB update the application 

and you might want to check:\
>>Search   stuffdb database setup
>>Search   .........




Current process, in future may be easier

When updating you want to hold on to a few parts of the old installation:

    Your database
            >>Search  stuffdb database setup

    And any modes from the parameters.py file that you have modified.

Here is a procedure that I think works quite well, it is a subset of your initial install

    Rename the directory where stuff is installed or move it in its entiretity
    to a new location ( this takes almost 0 time if you do it on the same drive )

    Download the zip file from the repo

        russ-hensel/stuffdb: A desktop gui system using qt to track all sorts of "stuff"
        >>Url   https://github.com/russ-hensel/stuffdb

    Unzip

    Move to where you had it before.  The app needs to run from a directory named ..../stuff
    do not change that name.

    Copy or move you database across

    With a file editor move any mode_..... methods you have altered, do not
    move other modes, they may have updates that will break the parmeters

    Make sure that choose_mode is calling you prefereed mode.

The new system should run now.

This process may change in the future if the database schema changes
See:

        Schema Updates · russ-hensel/stuffdb Wiki
        >>Url   https://github.com/russ-hensel/stuffdb/wiki/Schema-Updates








* [[Schema Updates]]