# Welcome

Welcome to the **Visual Studio Spell Checker** project.


This project is a Visual Studio editor extension that checks the spelling of comments, strings, and plain text as you type or interactively with a tool window. It can also spell check an entire solution, project, or selected items. It is based largely on the spell checker extension originally created by Noah Richards, Roman Golovin, and Michael Lehenbauer. This version has been extended as follows:
&nbsp;<ul><li>
It uses NHunSpell to perform the spell checking. As such, custom dictionaries can be added to spell check in different languages (OpenOffice versions 2, 3, and 4 dictionaries are supported).</li><li>
Added the ability to spell check the inner text of XML elements as well as certain attribute values.</li><li>
Added support for replacing all occurrences of a misspelling via the smart tag context menu (hold down the Ctrl key when selecting a replacement word).</li><li>
Added an Ignore Once option to the smart tag context menu to ignore a specific instance of a misspelled word.</li><li>
Fixed up various issues to skip text that should not be spell checked and to break up text into words correctly when escape sequences are present in the text.</li><li>
Added an interactive spell checking tool window to find and fix spelling errors in the current file.</li><li>
Added a solution/project spell checking tool window that is capable of spell checking an entire solution, a single project, or any combination of items selected in the Solution Explorer window.</li><li>
An option is available to spell check any WPF text box within Visual Studio.</li><li>
Several new spell checking options have been added and all of the spell checking options have been exposed and can be configured. Configurable options include:
&nbsp;<ul><li>
Specify one or more dictionary languages to use for spell checking. The package comes with several dictionaries for various languages.</li><li>
Specify additional folders to search for custom dictionaries or user dictionaries.</li><li>
Enable or disable spell checking as you type and whether or not solutions, projects, folders, and/or files are included in solution/project spell checking operations.</li><li>
Ignore words with digits, in all uppercase, and/or mixed case.</li><li>
Ignore .NET and C-style format string specifiers.</li><li>
Ignore words that look like filenames and e-mail addresses.</li><li>
Ignore words that look like XML elements in spell checked text.</li><li>
Treat underscores as separators.</li><li>
Various options for excluding specific elements of C# source code files from being spell checked.</li><li>
Exclude files from spell checking by filename wildcard pattern.</li><li>
Specify a list of XML elements in which the content should be ignored when spell checking XML files.</li><li>
Specify a list of XML attributes for which the value should be spell checked when spell checking XML files.</li><li>
Determine localized resource file language from the filename</li><li>
Configurations can be specified at any level (solution, project, folder, or file). Options can be inherited or overridden.</li></ul></li></ul>

## Making a Donation

If you would like to support this project, you can make a donation of any amount you like by clicking on the PayPal donation button below. If you would prefer to donate via check or money order (USD), please send me an e-mail at Eric@EWoodruff.us and I will reply with my mailing address.


[![Make donations with PayPal - It's fast, free and secure!](https://raw.githubusercontent.com/EWSoftware/VSSpellChecker/master/Docs/media/PayPal.gif)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=29KUXTJR48CRE)
				
The above method of donating is secure. PayPal guarantees your privacy and security. I never receive details of your payment other than the amount, your name, e-mail address, and any optionally entered information.


Thanks to those of you that have made a donation. It is much appreciated!



## See Also


#### Other Resources
<a href="e339cac1-9783-4c2a-919f-88436c78fef8">Installation Instructions and Usage Notes</a><br /><a href="548dc6d7-6d08-4006-82b3-d5830be96f04">Version History</a><br /><a href="https://github.com/EWSoftware/VSSpellChecker/blob/master/LICENSE" title="License Agreement">License Agreement</a><br />