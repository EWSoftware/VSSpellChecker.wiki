## Additional Dictionary Folders
This option lets you define a set of additional folders to search for dictionary files.  Enter the name of a
folder or click the "**...**" button to select a folder.  Relative paths are considered to be relative to the
configuration file's location.  For the global configuration, the paths should always be fully qualified.  For
solution, project, folder, and file-specific settings files, the folders should typically be relative so that if
the solution or project moves, the dictionary files can still be found.  You are prompted when adding a folder if
you would like to make it relative to the current configuration file.

Once a folder has been added, the **Default Language** combo box will be updated to contain any additional
languages for dictionaries found in the new folder.

To remove a folder, select it in the list and click the **Remove** button.  To clear the list of all
additional folders, click the **Clear** button.

For non-global settings, an option is available to inherit the additional dictionary folders from configurations
above the current one.  If enabled, any additional folders in the current configuration are added to those.  If
disabled, the settings in the current configuration will replace the inherited list of folders.  If not inherited
and the list is left empty, it effectively clears the list of additional dictionary folders.

## Default Language
This option defines the default language to use for spell checking.  The package comes with an English (en-US)
dictionary.  [[Custom dictionaries|Adding Custom Dictionaries]] can also be added and will be selectable here
once installed.

## Determine Localized Resource File Language from the Filename
This option allows you to specify whether or not to determine the dictionary language for localized resource
files based on their filename.  For example, if the file _LocalizedForm.de-DE.resx_ is opened in the XML file
editor, the German language dictionary will be selected and used automatically if available regardless of the
default language that has been selected.

## User Dictionary
This option lets you see the content of the current user dictionary and remove unwanted items.  User dictionaries
are language-specific and are associated with the currently selected default language.  As such, the content of
the list box will be updated when a different language is chosen.  To remove an entry, select it in the list and
click the **Remove** button.  The user dictionary files are stored in the same folder as the dictionaries with
which they are associated.  Typically this will be the local application data folder for global dictionaries.
They are named after the associated language with an *_User* suffix and a *.dic* extension (i.e. *en-US_User.dic*).

The **Import** button can be used to import a custom dictionary file.  The **Export** button can be used to
export the custom dictionary to a file for sharing.

