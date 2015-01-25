This category contains several options that let you fine tune how C# source code files are spell checked.  The following options are available.  All of them are disabled by default so that the associated elements are included for spell checking.

* **Ignore XML documentation comments (/// ... and /\*\* ... */)** - If enabled, XML documentation comments will be excluded from spell checking.  Unless disabled with the option below, standard delimited comments will still be included for spell checking.
* **Ignore delimited comments (/* ... */)** -  This is useful for excluding private comments that nobody will see except for developers and commented out code.  Unless disabled with the option above, delimited XML comments will still be included for spell checking.
* **Ignore standard single line comments (// ...)** - This is useful for excluding private comments that nobody will see except for developers and commented out code.
* **Ignore quadruple slash single line comments (//// ...)** - This option is useful for ignoring commented out code using the method recommended by StyleCop so that it does not produce style warnings.
* **Ignore normal string literals ("...")** - This is useful for ignoring string literals in code if you use resource files for localized text.  In such cases, the string literals are usually not valid words and enabling this option prevents the resource keys from showing up as spelling errors.
* **Ignore verbatim string literals (@"...")** - Verbatim string literals typically contain such things as filenames or multi-line text that is not usually considered text that needs to be spell checked.  Enabling this option prevents their content from being checked for spelling errors.

**NOTE:**  If you change any of the options in this category, any open editors will need to be closed and reopened for the new settings to take effect.
