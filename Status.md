Runs on my machine
* Notes part of app works pretty well -- should all work in a github download
* Also stuff, plants, planting, photos, album work fairly well, but github download db, is not populated for them
* Photos and Albums in pretty good shape, cosmetics need a lot of work
* Cosmetics still need a lot of work.
* Logging is still hyper active but this is normally not
noticeable.

A big update makes the system work with qt5 or qt6.  It is quite a mess.  Thinking I will remove qt5 support and require qt6 or move to a compatible system with pyside or qt6.  It will involve changing 90% of the files, I am not looking forward to it.

The database is a poorly structured sqlite.  But it works and is fast.  I do have an alternative postures db that works on my machine, but I do not have an upload of the db itself to github.  You could build one.  This is a start towards an old fashioned client server system for multiple users.  There are features in the sqlite system to run on a network with syncthing, but only one instance of the app at a time.


I have a sample db, sofar just for the notes part of the system, lets you add your own notes in
addition to the notes in the sample db.  Moving towards the time when the sample db has most of the
documentations for the system.

Version is available in stuffdb.py and in the about box.

