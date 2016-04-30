#Restore settings

 **This page is a placeholder for the upcoming web extension transition**  
 **Do not mind this page until this bold message is removed**  

YouTube + vX.X.X is now a WebExtension and as a result of this transition any previous settings need to be restored manually.  

To restore your previous YT+ settings follow these steps:

 - Open your Firefox browser
 - Enter `about:support` on your URL bar
 - In the `Application Basics` table click the `Show Folder` button
 - A desktop window will open
 - In that window open the folder `jetpack`
 - Open the folder `particle@particlecore.github.io`
 - Open the folder `simple-storage`
 - Open the file `store.json` with any text editor
 - Delete `{"particleSettings":` in the beginning
 - Replace `}}` with `}` in the end of the file
 - Copy all the text
 - Return to your Firefox browser and open a YouTube page
 - Open the YT+ settings by clicking the dark triangle located on the top right of your page
 - Click the 💾 (floppy disk) icon next to the `Reset` button
 - Paste the text you copied previously
 - Click `Save and load`

Your previous settings are now restored