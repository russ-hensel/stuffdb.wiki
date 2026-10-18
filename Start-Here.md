This page assumes that you have gotten through the install phase and your system is now running.
I will try to give you enough information so you can get around just a bit in the system.

The part of the system we will look at is called Notes.  Notes are basically fairly simple, they are bits of text that you can
read and write at will.  The trick with notes is being able to find the note you want quickly and easily.  

For that purpose the system for notes here has a couple of features.

Each note has additional information, here we will focus on just two, a "**title**" and "**key words**".  When you enter a note you
should always give the note a title, the title is how you search for notes.

A notes window should open automatically when the system starts.  This window is divided into tabs, somewhat like a web browser, but here each tab has a different purpose.  Lets work through the tabs from left to right

<img src="https://github.com/russ-hensel/stuffdb/blob/main/misc/stuffdb_notes.png" width="50%"  >

The first tab is **Criteria**, short for search criteria.  For now we will focus only on the "Key Words".  Key Words are similar to the search words used in a search engine like Google.  If you enter some words here when you press the >>Go... button the system will search for notes that have the key words you have entered.  The key words come from the title ( and other parts of the notes ) but not the main body or text of the notes ( this is in part to reduce the number of irrelevant hits in the search results ).  We will try an example in just a bit, but first, please just a bit more explanation.

Search is set up so that the system ignores some things about your key words: 

* order of the words
* all caps or all lower, and some other capitalization features
* simple plurals formed with an "s"

Lets start with some searches that I know work because some results are in the system as shipped.

Enter the key words "**criteria tab**" ( if you already have data in the criteria tab, clear it with the clear button ).  Then press >>Go... ( if you press enter in the key word field it is equivalent to pressing go ).  This will switch you to the list tab. This is a list of the notes that match the key word(s) you entered.  There may be several, the one I would like you to focus on has the title "**Notes CriteriaTab**".  

<img src="https://github.com/russ-hensel/stuffdb/blob/main/misc/stuffdb_notes_list.png" width="50%"  > 

Click on the row in the list with the title "**Notes CriteriaTab**".  This will shift you to the "Detail Tab" where you will find a note about using the criteria tab with a bit more detail than here.

<img src="https://github.com/russ-hensel/stuffdb/blob/main/misc/stuffdb_notes_detail_tab.png" width="50%"  > 

Take awry from this:

* You can find notes with the key word system.
* A the documentation about the system is in the system, except for a little in this wiki.

The wiki will have mostly be limited to documentation you need to get the system running and then use the system to find more documentation ( we are bootstrapping )

Lets search for a second example topic, which I know exists because I put it in, use some or all of the words: a example topic.

I will assume that you found it.



Next lets have you enter your first note of your own:
*From a Detail Tab 
  * Press Add on the top toolbar
  * Enter a title, have at least one uncommon word that should be fairly unique
  * Put in text for the note
  * Press Save on the top toolbar

*Go to the Criteria Tab
  * enter one or more of the words in the new notes title
  * press >>Go...
  * the system will go to the list tab which should list your new note.
  * click on the title and should see your note.

Next lets learn how to search from inside a note itself

Lines in the text that start with >> are intended to be commands to the system to do something.  One of the most common is the search command.  For example:

<pre>
   >>Search note criteria tab
</pre>

will do a search of the notes for the key words note criteria tab.  Click somewhere on the line then press >>Go... You will go to the list tab
for the criteria with the key words "note criteria tab", click on the tab to check if you wish.

The search command is so useful that I normally leave a few at the top of the text and automatically enter them for new topics.  I normally put in some searches for topics that are or might be closely related to the topic on view.  You can change this behaviour if you do not like it.

At this point you should be ready to read the documentation starting from the Note "**StuffDB Application Master Level0 Documentation**" which you should be able to find without much trouble.












