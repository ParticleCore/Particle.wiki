### YouTube Plus is now a Webextension for Firefox add-on users

Unfortunately there is no method available to import your previous settings automatically:

https://bugzilla.mozilla.org/show_bug.cgi?id=1214790

https://discourse.mozilla-community.org/t/updating-users-from-sdk-based-extension-to-webextension/9974

As a result of this the previous settings import process needs to be done manually.

Please follow this guide to import your previous settings to the new YouTube Plus version:

 - Open Firefox and enter the following in the URL bar: `about:support`
 - Click on the `Show Folder` button located in the `Application Basics` table
 - In the opened window open the folder named `jetpack`, then `particle@particlecore.github.io` and finally `simple-storage`
 - Open the file named `store.json` with any text editor
 - Copy **everything that is between, and only between** the `{"particleSettings":` at the start and the `}` at the end
 - Return to Firefox and open the YouTube Plus settings menu
 - Click on the floppy disk icon 💾 (left of the `Reset`button)
 - Delete the current settings located inside the text area and paste the settings you copied from the previous file
 - Click on `Save and load` to save your previous settings in the new YT+ version
 - Restart Firefox and check if the settings have been imported correctly

NOTE: The webextension warning box will show up again after importing your previous settings and this is normal, just click the close button.