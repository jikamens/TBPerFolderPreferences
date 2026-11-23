# "Per Folder Preferences" Thunderbird Extension

This extension allows you to cause Thunderbird preferences which are not typically linked to specific accounts or folders to change dynamically depending on which folder you are currently viewing within the application.

For example, for some folders I want messages I view to be marked read automatically, but for other folders I don't. Thunderbird only allows this behavior to be configured globally, not per account or per folder, but with this extension, I can fix that.

To use this extension, you install it, open its preferences, and add rules specifying regular expressions to match against the account name and folder path, and the corresponding preference names and values to set when there are matches. Leaving the account name and/or folder regexp blank in a rule causes it to apply to all accounts and/or folders. The first matching rule for any particular preference is used, so to specify a default value for a preference that you are changing for some accounts or folders, create a rule after all the other rules for that preference, with the account and folder regexps blank, the preference name, and its default value.

# Installing

This extension isn't currently available for install from [addons.thunderbird.net](https://addons.thunderbird.net/) because the site's moderators currently aren't accepting new extensions which use "experimental" APIs [\[ref\]](https://thunderbird.topicbox.com/groups/addons/T6ff545fb6d479da5-Mfe069c1a662e96b77032d2a3) and there's no way to implement the functionality in this extension without experimental APIs.

Therefore, to install the extension, do the following:

1. Go to [the releases page](https://github.com/jikamens/TBPerFolderPreferences/releases) and download the file "PerFolderPreferences.xpi" from the most recent release.
2. In Thunderbird, select "Add-ons and Themes" from the hamburger menu (menu button with three horizontal lines in the corner of the window).
3. In the Add-ons Manager, click the gear icon under the search button and select "Install Add-on From File…".
4. Select the PerFolderPreferences.xpi file which you previously downloaded.

Once you've installed the extension this way, you'll get updated to new versions from GitHub automatically.

# Home page

<!-- https://addons.thunderbird.net/thunderbird/addon/per-folder-preferences/ -->
[https://github.com/jikamens/TBPerFolderPreferences](https://github.com/jikamens/TBPerFolderPreferences)

# Author

Jonathan Kamens <[jik@kamens.us](mailto:jik@kamens.us)>

# Copyright

This Source Code Form is subject to the terms of the Mozilla Public
License, v. 2.0. If a copy of the MPL was not distributed with this
file, you can obtain one at https://mozilla.org/MPL/2.0/.

## Generative AI policy

This project does not solicit or accept work produced with substantive assistance from generative AI. Only [hand-crafted code][hcc] is welcome here.

[hcc]: https://handcraftedcode.org
