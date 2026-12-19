Mentions
========

The Mentions module offers Twitter like functionality, recording all references
to a user's username - using the [@username] or [@#uid] filter format - from
various locations, providing a centralized page to track all mentions.



Features
--------------------------------------------------------------------------------

* Tracks Mentions on any Entity.
* An Input filter to convert [@username] or [@#uid] to the user's profile.
* Customizable input ([@username], [@#uid]) and output (@username) patterns,
  including support for the Token module.
* Optional: autocompletion of mentions in plain textareas, using the jQuery
  textcomplete library. It does not work in editors such as CKEditor 5 or
  TinyMCE, so on a text format that uses one of them, mentions are typed by
  hand (the filter still works). Only people with the 'Use Mentions
  autocomplete' permission get suggestions. A configuration option is available
  to prevent loading the textcomplete library.
* Integrations with:
  * Machine name - Use a Machine name field as the mention source.
  * Rules - React to created, updated and deleted mentions.
  * Views - Display a list of all mentions, mentions by user, and more.



jQuery textcomplete - Autocompletion of mentions (plain textareas only)
--------------------------------------------------------------------------------

The jQuery textcomplete library adds autocompletion of mentions. It only works
in plain textareas: on a text format with an editor such as CKEditor 5 (the
default for the Basic format) or TinyMCE, no suggestions appear. To see it, use
a text format that has the Mentions filter enabled and no editor.

Version 0.3.6
(MIT license) is included in the module's textcomplete folder, so no download is
needed. Only the library's built files (textcomplete/dist) and its license are
included.

If the Libraries API module is installed and a copy of the library exists in a
libraries folder as 'textcomplete' (eg. libraries/textcomplete), that copy is
used instead.

Autocompletion can be turned off with the 'Load textcomplete library' setting on
the Mentions configuration form.

Suggesting names lets people see who has an account, so it needs the 'Use
Mentions autocomplete' permission. Authenticated people are given it when the
module is installed or updated; anonymous visitors are not. Grant it to other
roles on the Permissions page if you want them to get suggestions.



Usage / Configuration
--------------------------------------------------------------------------------

Once installed, the Mentions filter needs to be enabled on your desired Text
formats, this can be done via the Text formats page.
* http://[www.yoursite.com/path/to/backdrop]/admin/config/content/formats

Customisation settings for input and output patterns are available via the
Mentions configuration form:
* http://[www.yoursite.com/path/to/backdrop]/admin/config/content/mentions


License
-------

This project is GPL v2 software. See the LICENSE.txt file in this directory for
complete text.

Current Maintainers
-------------------

- docwilmot (https://github.com/docwilmot)
- stpaultim (https://github.com/stpaultim)

Credit
-------

Mentions was written and is maintained for Drupal by Stuart Clark (deciphered).
- http://stuar.tc/lark

