Please see the [[readme|https://github.com/AntonyCorbett/JWLMerge/blob/master/Readme.md]] file for basic information on JWLMerge. Below is a description of the various functions.

# Merging Backups

Proceed as follows to merge multiple backup files into one:

1. Drag and drop 2 or more backup files into the JWLMerge window.
1. By default, all of the data from all backup files is merged, but you may optionally uncheck Notes, Bookmark, Underlining and Tags for individual backup files.
1. Click the **MERGE** button.
1. Specify the name and location of a new backup file containing the merged product.
1. The process usually takes a few seconds to complete, after which you can import the newly-created backup file to your device(s).

Note that JWLMerge carefully merges data from multiple files. Where it finds duplicate information it only retains a single copy. Where the same information appears in 2 or more backups (e.g. notes) it uses the latest version.

# Viewing Backup Details

Hover your mouse over the **DETAILS** button to view of summary of the main data contained in a backup file. Click the **DETAILS** button to display additional detailed information. You can keep several Detail windows open at the same time. The Detail window provides a raw view of the database that is at the heart of a JWL backup file. Select a **Data Type** from the left-hand column to display the corresponding table's data in the right-hand column. The views are read-only - you can't modify this data.

# Redacting Notes

The Detail window can be used to redact notes within a backup file. Use the 2nd button bottom left of the window. This function replaces all of your notes with "Lorem-Ipsum" text - the original notes are completely lost. This is generally only used when you want to pass a backup file to someone else (e.g. for some technical help) but you know that the notes contain sensitive data. As soon as the function completes, the original backup file is updated in place.

# Removing Favourites

The Detail window contains a command to remove all of the favourites from a backup (3rd button bottom left). As soon as the function completes, the original backup file is updated in place.

# Import Bible Notes

JWLMerge allows you to import Bible notes into a backup file. This is an advanced function and requires you to prepare your notes in a particular way before importing. The function is useful if you maintain a collection of research notes using other software as these can be made available in JW Library. To import a text file containing your notes, go to the **DETAILS** page of a backup file and click the **Import Bible Notes** button (bottom left of the window).

## Text File Format

JWLMerge needs to be able to determine which Bible is used and which verse each note corresponds to. The required format of the imported notes file is described below:

1. The file should be in text format with a "txt" extension.
2. The first line of the file should specify the Bible version, e.g. [BibleKeySymbol=nwtsty]
3. The second line of the file should specify the language, e.g. [MepsLanguageId=0]

The values to use for items 2 and 3 above can be discovered by opening the **Details** page of one of your existing backup files and examining the **KeySymbol** and **MepsLanguage** columns in the **Location** grid.

Your notes follow. Each note should start with a verse specification in the following form:

`[BOOK:CHAP:VS:WORD1:WORD2:COL]`

* BOOK = the 1-based Bible book index, e.g. 1 = Genesis, 66 = Revelation.
* CHAP = the chapter.
* VS = the verse.
* WORD1 = the 0-based index of the first token in the verse to which the note applies.
* WORD2 = the 0-based index of the last token in the verse to which the note applies.
* COL = the colour index to use.

An abbreviated form of the verse specification can also be used as follows:

`[BOOK:CHAP:VS]`

This means the note applies to the _whole_ verse.

The remaining content is the body of your note. You can use multiple lines. If the first line of a multi-line note is less than or equal to 50 characters in length then it is used as the note's title.

## Example

By way of example, the contents of a very simple import file are shown below. Both of the notes are on Genesis 3:15; the first refers to the verse as a whole and the second to a single word in the verse:

```
[BibleKeySymbol=nwtsty]
[MepsLanguageId=0]

[1:3:15]
First Prophecy

A prophecy. A covenant. The brevity and symbolic language of the 
statement left many questions unanswered!

[1:3:15:4:4:0]
Enmity

There was also enmity on the part of the woman toward the Serpent. 
Satan had called into question the integrity of every one of God's 
intelligent creatures, including all the angels ... they could not 
do otherwise than feel a loathing toward him.
```
## Example 2

The repository contains another sample notes file based on the Jamieson-Fausset-Brown commentary of 1871 which is in the public domain. Please see under the "SampleBibleNotes" folder.

## Notes

You cannot apply any formatting to the notes - this is not supported in JW Library.

The import routine checks for a matching note by comparing the verse specification (as described above) _and_ the title. Thus you may have multiple notes on a single verse with each differentiated by its title. If a match is found it is updated (if the content has changed). If a match is _not_ found a new note is inserted. Existing notes that do not have a matching entry in the import file are retained.

