Welcome to the **Visual Studio Spell Checker** project.

This project is a Visual Studio editor extension that checks the spelling of comments, strings, and plain text
as you type or interactively with a tool window.  It is based largely on the spell checker extension originally
created by Noah Richards, Roman Golovin, and Michael Lehenbauer.  This version has been extended as follows:

* It uses NHunSpell to perform the spell checking.  As such, custom dictionaries can be added to spell check in
different languages (OpenOffice versions 2, 3, and 4 dictionaries are supported).
* Added the ability to spell check the inner text of XML elements as well as certain attribute values.
* Added support for replacing all occurrences of a misspelling via the smart tag context menu (hold down the
Ctrl key when selecting a replacement word).
* Added an Ignore Once option to the smart tag context menu to ignore a specific instance of a misspelled word.
* Fixed up various issues to skip text that should not be spell checked and to break up text into words
correctly when escape sequences are present in the text.
* Added an interactive spell checking tool window to find and fix spelling errors in the current file.
* Some new spell checking options have been added and all of the spell checking options have been exposed and
can be configured.  Configurable options include:

  * The default language to use for spell checking.
  * Enable or disable spell checking as you type.
  * Ignore words with digits.
  * Ignore words in all uppercase.
  * Ignore .NET and C-style format string specifiers.
  * Ignore words that look like filenames and e-mail addresses.
  * Ignore words that look like XML elements in spell checked text.
  * Treat underscores as separators.
  * Various options for excluding specific elements of C# source code files from being spell checked.
  * Exclude files from spell checking by filename extension.
  * Specify a list of XML elements in which the content should be ignored when spell checking XML files.
  * Specify a list of XML attributes for which the value should be spell checked when spell checking XML files.
  * Specify additional folders to search for dictionaries.
  * Determine localized resource file language from the filename
  * Configurations can be specified at any level (solution, project, folder, or file).  Options can be inherited or overridden.

## Making a Donation
If you would like to support this project, you can make a donation of any amount you like by clicking on the
PayPal donation button below. If you would prefer to donate via check or money order (USD), please send me an
e-mail at Eric@EWoodruff.us and I will reply with my mailing address.

[![Make donations with PayPal - It's fast, free and secure!](http://ewsoftware.github.io/SHFB/media/PayPal.gif)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=29KUXTJR48CRE)

The above method of donating is secure. PayPal guarantees your privacy and security. I never receive details
of your payment other than the amount, your name, e-mail address, and any optionally entered information.

Thanks to those of you that have made a donation. It is much appreciated!
