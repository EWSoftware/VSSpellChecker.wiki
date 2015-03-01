This category lets you indicate whether or not to import code analysis dictionaries in the project for use in spelling checking.  The imported options are only applied to the spell checked elements (comments, strings, XML content, attribute values, etc.).  To be imported, the code analysis XML file must appear in the project of the file being spell checked and must have its *Build Action* property set to `CodeAnalysisDictionary`.

* **Import project code analysis dictionaries if present** - This option is enabled by default and controls whether or not the code analysis dictionaries are imported.  If disabled, all of the following options are ignored.
* **Treat unrecognized words as misspelled words** - This option is enabled by default and will cause unrecognized words in the dictionary to be treated as misspelled words.  Adding a `SpellingAlternates` attribute to the `Word` element allows you to specify a list of one or more comma-separated words to offer as suggested replacements.
* **Treat deprecated terms as misspelled words** - This option is enabled by default and will cause deprecated terms in the dictionary to be treated as misspelled words.  The preferred alternate is offered as the suggested replacement.  If the preferred alternate is camel cased, spaces are inserted before each capital letter.
* **Treat compound terms as misspelled words** - This option is enabled by default and will cause compound terms in the dictionary to be treated as misspelled words.  The compound alternate is offered as the suggested replacement.    If the compound alternate is camel cased, spaces are inserted before each capital letter.
* **Treat casing exceptions as ignored words** - This option is disabled by default.  If enabled, casing exceptions in the dictionary will be treated as ignored words.  Typically, casing exceptions are in all uppercase or camel case.  Camel cased words are always ignored.  All uppercase words are ignored if the *Ignore words in all uppercase* option in the *General Settings* category is enabled.  This option may be of use if that option is disabled so that acronyms in all uppercase within this category are not spell checked.
* **Recognized Word Handling** - This option controls how recognized words in the dictionary are treated.  The available options are:
  * **None** - Recognized words are not imported and are spell checked in the normal manner.
  * **Treat all as ignored words** - Recognized words are treated as ignored words and will not be offered as suggested replacements for misspelled words.  This is the default setting.
  * **Add all to dictionary** - Recognized words are added to the dictionary and will be offered as suggested replacements for misspelled words.
  * **Spelling attribute determines usage** - An optional `Spelling` attribute on each `Word` element determines how each recognized word is handled.  If set to `Add`, the word is added to the dictionary.  If set to `Ignore`, the word is treated as an ignored word.  If set to `None`, any other value, or is omitted, the word is not imported and will be spell checked in the normal manner.

Below is an example of a code analysis dictionary file with the extra attributes used by the spell checker.

**Tip:** Once you have configured and saved the settings, you can open the code analysis dictionary file itself to see how the words within it are treated.

``` XML
<Dictionary>
  <!-- This is a code analysis dictionary used for Visual Studio code analysis.
       See http://msdn.microsoft.com/en-us/library/bb514188.aspx -->
  <Words>
    <Unrecognized>
      <!-- SpellingAlternates is a comma-separated list of alternate spellings
           to offer as suggestions -->
      <Word SpellingAlternates="literally, precisely">verbatim</Word>
    </Unrecognized>
    <Recognized>
      <!-- The Spelling attribute tells the spell checker how to treat the word:
           Add = Add to dictionary
           Ignore = Ignore word
           None/other value/attribute omitted = Not handled, pass through as a
           normal word -->
      <Word Spelling="Add">yadda</Word>
      <Word Spelling="Ignore">Epg</Word>
      <Word Spelling="Ignore">Mvp</Word>
      <Word>Gui</Word>
      <Word Spelling="Ignore">Mru</Word>
      <Word Spelling="Ignore">Kpi</Word>
      <Word Spelling="Ignore">Hsl</Word>
      <Word Spelling="Ignore">Rgb</Word>
      <Word Spelling="Ignore">Bim</Word>
      <Word>Appender</Word>
    </Recognized>
    <Deprecated>
      <!-- The preferred alternate is offered as the suggested replacement -->
      <Term PreferredAlternate="yadda">blah</Term>
      <Term PreferredAlternate="Elements">NuoGui</Term>
    </Deprecated>
    <Compound>
      <!-- The compound alternate is offered as the suggested replacement with
           spaces inserted after each capital letter. -->
      <Term CompoundAlternate="BigBox">bigbox</Term>
    </Compound>
  </Words>
  <Acronyms>
    <!-- These are treated as ignored words if the option is enabled -->
    <CasingExceptions>
      <Acronym>LCID</Acronym>
      <Acronym>UI</Acronym>
      <Acronym>SQLite</Acronym>
    </CasingExceptions>
  </Acronyms>
</Dictionary>
```