Very rough first draft -- missing markup 


<details>
<summary>Table of Contents</summary>

- [Introduction](#introduction)
- [Buttons at the Top](#buttons-at-the-top)
- [Buttons at the Bottom](#buttons-at-the-bottom)
- [ScreenShot](#screenshot)

</details>

## Introduction

I have written a system that might be titled "Knowledge Base of Notes" as it constitutes

* A database of notes 
* A search engine for finding a note of interest  
* Added features that i will describe in a bit 

The user interface is that of a Multi Document Interface, each document with
a set of tabs or tab-pages.

A note is mostly unstructured text entered in a built-in basic text editor.
The note ( in a tab called "Detail" ) is one tab of a tabbed document.
Each note should be given some sort of title, because that is nice, and
because it is a mainstay for the search.

Search for notes ( from a "Search" tab ) is based on criteria about the note, often but not limited to the
key words for the note.  ( the key words are derived from the note, but as of now
principally all the words in the title and then some more )

You enter your key words for the search and get a list of all the notes ( in a "List" Tab ) that:

* have all the key words ( ignoring capitalization, much punctuation, and simple plurals ) 

Clicking on one of the search results displays the corresponding Note, in the same text
editor where you can view/edit the note.

A list of the notes you have visited since opening the note window in in another ( "History" )
tab.

Access on my, albeit quite powerful, laptop is sub-second for unoptimized databases
of tens of thousands of notes/records.

There are some powerful variations on the db and searching that I will skip in this overview.

## Hyperlinking

What about hyperlinking between topics I hear you ask:

I have implemented hyperlinked in what I believe is a fairly unique way.  A link is to a search,
not a specific note.  What you do is embed a search in the text as follows: ( here 3 different
searches in one text note ):

>>search system overview
>>search system detail
>>search uniqueword1


You place your cursor somewhere on a search line and press the Go >> key ( or on the context menu )
and the document window does a key word search on what words follow >>search

There are some advantages to this type of hyperlinking over one that links to a specific item

* one link can link to many results
* links can adapt to note that were not in the system at the time of note creation
* creating unique words like uniqueword1 can give you a unique link. ( one of several ways )

There is more to this search, but again this is just an overview.

## Code in a Note = Snippets ++

Python Code snippets:

A note system like this might be a good place to keep code snippets.  This system
can do that BUT can also execute them.  The part of the note that does this looks
like the sample below and can run by pressing the Go >> button:
<pre>
>>Py keys, values, and items functions
a_dict    = { "key_0": "value_0",
                  "key_1": "value_1",
                  "key_2": "value_2",
                  "key_3": "value_3",
                  }

print( f"keys   function { a_dict.keys( ) = }" )
print( f"values function { a_dict.values( ) = }" )
print( f"items function { a_dict.items( ) = }" )

>>end
</pre>
--------------------- would give ---------------

keys, values, and items functions

keys   function  a_dict.keys( ) = dict_keys(['key_0', 'key_1', 'key_2', 'key_3'])
values function  a_dict.values( ) = dict_values(['value_0', 'value_1', 'value_2', 'value_3'])
items function  a_dict.items( ) = dict_items([('key_0', 'value_0'), ('key_1', 'value_1'), ('key_2', 'value_2'), ('key_3', 'value_3')])

But wait suppose you would rather have a Bash snippet
<pre>
>>Bash  -------- list *.py files-------
ls *.py
cd ~
ls *.sh

>>end
</pre>

This may be more than you want, you just want to go to a url
<pre>
The Real Python Podcast – Real Python
>>url   https://realpython.com/podcasts/rpp/
</pre>
<pre>
Or maybe shell out ( like a double click ) on a file name:
</pre>
<pre>
>>shell  ~/Hands On Qt For Python Developers preview (342)/Hands On Qt For Python Developers preview - Unknown.pdf

>>shell  ~/sqlalchemy.pdf

>>shell   ~/dsc01410.jpg
</pre>

Or maybe you want to launch Spyder in a conda environment:
<pre>
>>bash ----- launch  Spyder in python 3.13

source /home/russ/anaconda3/etc/profile.d/conda.sh
conda activate py_13

spyder

conda deactivate
>>end
</pre>

There are more embedded commands = hyper-commands = still looking for a name.
  <!-- This text is hidden and won't appear in the rendered wiki -->

## Screenshot
This is the result of running >>Go... on a >>Py section of a note.
( note: keeping screenshot up to date is a task that still eludes us, hopefully this is close enough )
Open in a new tab/window for a full size view.
<img src="https://github.com/russ-hensel/stuffdb/blob/main/misc/go_py.png" width="50%"  >
 
