# Version 2015.2.21.0

This release contains a significant change in the way the spell checker configuration options are handled. There is one global configuration as before. However, spell checker configurations can now be created within solutions at the solution, project, folder, and file level. This allows you to define different settings at each level while inheriting the options that are not changed from higher level configurations. A new configuration editor window is used to modify the global configuration settings and all configuration settings files within a solution. See the <a href="7b2bc3bb-5b5c-4d17-a88e-d58b476e49ab">Configuration Files</a> topic for more information.


Other changes in this release:
&nbsp;<ul><li>
Fixed up an issue in the `CommentTextTagger` that was causing it to not spell check XAML elements and some XML elements.</li><li>
Fixed `SquiggleTaggerProvider` so that it does not create unnecessary duplicate instances on views when called multiple times.</li><li>
Added the back tick (\`) and ellipsis (…) characters as valid word break characters.</li><li>
Moved some configuration settings to different pages to better group the options.</li><li>
Split the Excluded Extensions option out on to its own page and made it a list-based property.</li><li>
Added support for specifying additional dictionary folders. These will be searched for dictionaries to make available as a selectable language for spell checking and can be solution, project, folder, or file-specific.</li><li>
Added a configuration option to specify whether or not to determine the dictionary language for localized resource files based on their filename. For example, if the file _LocalizedForm.de-DE.resx_ is opened in the XML file editor, the German language dictionary will be selected and used automatically if available regardless of the default language that is specified in the configuration settings.</li></ul>

## See Also


#### Other Resources
<a href="548dc6d7-6d08-4006-82b3-d5830be96f04">Version History</a><br />