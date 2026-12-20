Runs on my machines and a few friends.
* Notes part of app works pretty well -- should all work in a github download.
* Also stuff, plants, planting, photos, album work fairly well, but github download db, is not populated for them
* Photos and Albums in pretty good shape.  Using for my photos.  Would you like to beta test 
* Cosmetics still need a lot of work.
* Logging is still hyper active but this is normally not
noticeable.
* Several new features
* Some new features require code not in repository, this may involve integration with claude and firefox.  
* Voice input for note/text fields requires some modules that are not well documented.

A big update makes the system work with qt5 or qt6.  I have done this with qtpy, and it is done and running ok.  Seems ok for at least the notes.  Slowly features are creeping in which may require qt6, I will keep using qtpy but will no longer test for qt5.

With this working I changed some of the basic infrastructure so some stuff if broken again.  Hope to fix soon ( dec 2026 )

The database is a poorly structured sqlite.  But it works and is fast.  I do have an alternative postgres db for the notes part of the system. Again it works on my machine, but I do not have an upload of the db itself to github. This is a start towards an old fashioned client server system for multiple users.  There are features in the sqlite system to run on a network with syncthing, but only one instance of the app at a time.


I have a sample db, so far just for the notes part of the system, it lets you add your own notes in
addition to the notes in the sample db.  Moving towards the time when the sample db has most of the
documentations for the system, some notes on Linux and a large number of examples of Python code.

Version is available in stuffdb.py and in the about box.

