To set the spelling tag underline color, select **Tools | Options | Environment | Fonts and Colors** and select
the **Spelling Error** display item.  The default color is magenta.  All other spell checker options are found
in the configuration editor that appears when you select **Tools | Spell Checker | Edit Global Configuration** or
open a _.vsspell_ configuration file within a solution or project.  They are divided into several categories
described below.

* [[Dictionary Settings]]
* [[General Settings]]
* [[C# Options]]
* [[Ignored Words]]
* [[Excluded Filename Extensions]]
* [[XML Files]]

Once you have finished making changes to the configuration options, save the file.  Global configuration options
are saved to a file in the local application data folder where the custom dictionaries are kept and will be used
by all versions of Visual Studio in which the spell checker package is installed.  Solution, project, folder, and
file-specific settings files are stored within the solution or project to which they apply.

**NOTE:** In general, you must close and reopen a spell checked file for any modified settings to take effect.
The exception is removing words from the user dictionary.  Changes to it are immediate.

To reset the configuration to its default state, click the **Reset** button.  All options with the exception of
the user dictionary are reset to their default value.  Use the **Dictionary Settings** category to remove words
from the user dictionary.
