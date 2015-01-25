To set the spelling tag underline color, select **Tools | Options | Environment | Fonts and Colors** and select the **Spelling Error** display item.  The default color is magenta.  All other spell checker options are found in the configuration dialog box that appears when you select **Tools | Spell Checker | Edit Configuration**.  They are divided into several categories described below.

* [[General Settings]]
* [[Default Language and User Dictionary]]
* [[Ignored Words]]
* [[XML Files]]
* [[C# Options]]

Once you have finished making changes to the configuration options, click the **Save** button.  The changes are saved to an XML file in the local application data folder where the custom dictionaries are kept and will be used by all versions of Visual Studio in which the spell checker package is installed.

**NOTE:** In general, you must close and reopen an editor window for any modified settings to take effect.  The exception is removing words from the user dictionary.  Changes to it are immediate.

To reset the configuration to its default state, click the **Reset** button.  All options with the exception of the user dictionary are reset to their default value.  Use the **Default Language/User Dictionary** category to remove words from the user dictionary.

