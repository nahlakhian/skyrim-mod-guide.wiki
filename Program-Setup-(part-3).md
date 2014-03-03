So far we have:

1. Skyrim installed outside of Program Files.

2. Organizational folders in place.

What now? The hard part. Kinda.

## Mod Organizer

I want everyone to understand what Mod Organizer is, and what it does. It has a number of features which assist us in advanced mod management.

The biggest thing MO does is NOT INSTALL ANYTHING. It saves the mods you're using in a subfolder ("/Mod Organizer/Mods/modname/"). When you execute an executable file from within MO, it uses virtual folders to make programs THINK that the files are installed to that location. It decides what files are included by the priority designated. For example, lets make up 2 mods for the example below.

Mod 1: Hats of Skyrim

Features:

> Replaces the textures of all leather crafted helmets with baseball cap textures.
> Adds a vendor that sells all these items to the Whiterun market.

Mod 2: Skyrim Helmet Storage

Features:

> Adds a new mannequin that is just a head, for displaying a helmet.
> Replaces leather crafted helmets with football helmets.

So, you want the textures from mod 1, and the functionality of both mods (vendor from 1, helmet mannequin from 2). So you add both mods to MO, and you sort it with BOSS. It places Mod 2 second. That doesn't mean that you're stuck with Mod 2's textures. You go to the left pane of MO, and move Mod 1 lower in the texture priority, so that the baseball cap textures take priority, and you get your baseball caps, NOT football helmets.

Well, football season starts, and you start to regret your decision. Instead of reinstalling mods, and having issues of that nature, you just drag mod 2 below mod 1 on the list, and you're done! You've told MO that you want to load the helmet textures.

Ultimately, this is the power of Mod Organizer.

The biggest difference is load order. Skyrim mod loading has 2 different important factors in load order:

 * ESP Load Order

 * Resource Load Order

MO (Mod Organizer) can alter BOTH of these things. In the main Mod Organizer window, there are 2 sections -- one for each.

 * Open Mod Organizer.

 * It will ask you if you want tutorials. If you're not experienced, LEAVE THEM ON. They're a little tedious, but read them!

 * The left window is the mod list. This window controls what mods overwrite each other. The lower in the list, the higher the priority. For example, if you have Hats of Skyrim, and Hats of Skyrim HD Texture Upgrade, you would add Hats of Skyrim HD Texture Upgrade BELOW Hats of Skyrim, so that it overwrites the textures.

 * The right window is the ESP load order window. An ESP is the functionality of a mod. For example, if you had Skyrim Helmet Storage, and Skyrim Helmet Storage Right Tilt Patch, you would prioritize the patch to load AFTER the mod it is patching. So Skyrim Helmet Storage.esp would be the #1 on the list, and Right Tilt Patch would be #2.

 * Above the right window is the launching area. If you've already installed BOSS and SKSE prior to this step, they should be added automatically to the drop down list. If they are not, you can either click the gear icons on the top left of the MO window, or select the "Edit..." option under the drop down menu.

 * Once within the Modify Executables popup, you can add a Title, Binary (executable), any necessary arguments (uncommon to have arguments), and Overwrite Steam ID (again, uncommon). When you have added new information to these fields, you MUST CLICK ADD for it to be saved. Similarly, selecting a mod, and clicking remove will remove that option. Example below.
> *     Title: BOSS
> *     Binary: browse to - C:\Program Files (x86)\Steam\SteamApps\common\Skyrim\BOSS\BOSS.exe
> *     Start in: Blank
> *     Arguments: Blank
> *     Click add

 * Add SKSE, BOSS, Boss Userlist Manager (BUM), TES5EDIT, and Wrye Bash using this method.

Now you have successfully completed basic configuration for Mod Organizer.

***

Skyrim Performance Monitor

 * Launch Skyrim Performance Monitor

 * Click Setup (in the bottom right area of the window.

 * Skyrim Ini File Path should be set to "C:\Skyrim Utilities\Mod Organizer\profiles\Default\skyrimprefs.ini" or the similarly formatted alternative that you used for Mod Organizer. Find the file with the "Search..." button to avoid mistakes.

 * Skyrim Main Program File Path should be "C:\Games\Skyrim\TESV.exe" or the similarly formatted alternative you used for Mod Organizer. Find the file with the "Search..." button to avoid mistakes.

 * Skyrim Launcher File Path should be set to "C:\Skyrim Utilities\Mod Organizer\ModOrganizer.exe" or the similarly formatted alternative you used for Mod Organizer. Find the file with the "Search..." button to avoid mistakes.

 * Check the following Boxes:
> *     Attempt Support for Custom D3D9.dll
> *     Display the "Memory (MB) / VRAM (MB)...
> *     Display the "CPU % / GPU %...
> *     Display the "Total VRAM (MB) Graph.

 * Ensure your video card is selected in the Primary Gaming Video Card: drop down box.

 * Select any options you would like for In-Game Counters. Click "Save".

 * Click Launch Skyrim to ensure that it launches Mod Organizer. If it does not, repeat the steps listed above.

To ensure these steps have been successful, click Launch Skyrim from within Skyrim Performance Monitor. Mod Organizer should load. Select "Skyrim" from the drop down menu, and click "Run" to ensure that Skyrim successfully launches.

Bonus early section:

Mod Organizer mod installation

If you recall from part 2, we created an archive called "SKSE Data - No EXE or DLL" and placed it into our Mod Archives folder. If this file is not here, review these steps, and repeat them.

 * Open Mod Organizer (MO)

 * Click the Box with Disc icon in the top left corner of MO.

 * Browse to your Mod Archives folder. It should be in your favorites if you added it.

 * Select "SKSE Data - No EXE or DLL" and click "Open"

 * The new window will allow you to rename the mod. This does not have an effect on anything except what you see while you're sorting the mods. This is great for mods that have patches that are named "HD Textures" instead of "Skyrim Hats - HD Textures". NEVER install any mod without making sure the name is something that another person could figure out. We are all capable of forgetting, and a couple seconds now can save us from an hour of problems later.

 * Click Ok.

 * Check "SKSE Data - No EXE or DLL" in the left window.

Congratulations! You've just installed a mod!

