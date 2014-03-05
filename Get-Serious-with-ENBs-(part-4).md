So, part 4. This is where things get serious. From the previous posts, you should have:

 * Directories set up for organization.
 * Skyrim and multiple utilities installed
 * SKSE installed via Mod Organizer and manual addition
 * ENBSeries added into ENB Manager

Now, we're going to install an ENB!

ENB Setup with ENB Manager and Mod Organizer

ENBs are a bit fluid. Not all are formatted the same in the archives you download. Some separate out .ini tweaks they recommend into folders, some have multiple settings options, and some even separate further into color settings, and different main ENB files.

I'll make up a fictional ENB for learning purposes. We'll call it SOD's Fantastic ENB. I'll make it formatted as oddly as I can, so that you can understand what to do.


    SOD's Fantastic ENB.rar
        SOD's Fantastic ENB (folder)
            Base ENB
                ENB Files (folder)
                    SweetFX (folder)
                    enbseries.ini
                    enblocal.ini
                    (other files like d3d9swe.dll, injector.ini, enbeffectprepass.fx, enbeffect.fx, these will be different depending on the ENB)
                Colors (folder)
                    Red (folder)
                    SweetFX_settings.ini
                    Blue (folder)
                    SweetFX_settings.ini
                    Natural (folder)
                    SweetFX_settings.ini
                    Realistic (folder)
                    SweetFX_settings.ini
            More Bleak ENB (folder)
                ENB Files (folder)
                    SweetFX (folder)
                    enbseries.ini
                    enblocal.ini
                    (other files like d3d9swe.dll, injector.ini, enbeffectprepass.fx, enbeffect.fx, these will be different depending on the ENB)
                Colors (folder)
                    Red (folder)
                    SweetFX_settings.ini
                    Blue
                    SweetFX_settings.ini
                    Natural
                    SweetFX_settings.ini
                    Realistic
                    SweetFX_settings.ini
            Cinematic ENB (folder)
                ENB Files (folder)
                    SweetFX (folder)
                    enbseries.ini
                    enblocal.ini
                    (other files like d3d9swe.dll, injector.ini, enbeffectprepass.fx, enbeffect.fx, these will be different depending on the ENB)
                Colors (folder)
                    Red (folder)
                    SweetFX_settings.ini
                    Blue (folder)
                    SweetFX_settings.ini
                    Natural (folder)
                    SweetFX_settings.ini
                    Realistic (folder)
                    SweetFX_settings.ini
            Data (folder)
                textures (folder)
                meshes (folder)
        readme.txt


Looks complicated, right?

Lets create a new folder in the Skyrim Utilities working directory. You may want to make a working directory in the ENB Manager folder. Your call. Lets call the folder "SOD ENB - More Bleak - Blue"

 * Find the folder that contains enbseries.ini and enblocal.ini under "More Bleak ENB"

 * Copy the files in this directory to your "SOD ENB - More Bleak - Blue" folder that you created in the working directory.

 * Copy the file from the "/Colors/Blue/" to the working folder as well.

 * Now, this folder is ready to be added to ENB Manager.

 * Remove the Data directory from the ENB folder.

 * Archive this folder (zip/7z/rar), and name is "SOD ENB - Data"

 * Open ENB Manager.jar from the "/Skyrim Utilities/ENB Manager/" folder.

 * The top section, Configs, is where you can select and set up your different ENB configurations.

 * The left section is Files, where the files you've added are listed.

 * There's a small subsection in the middle called ENB Version. The folder you added in a previous guide should appear here. If you downloaded v0.251 and named the folder 251, it should appear.

 * The right section is the palette. This shows the enbpallete.bmp that will be loaded.

 * Now, create a new Config by pressing "New" in the top Config Section. Name it whatever you're calling your setup of ENB.

 * On the bottom of the files section (left window), press "Add".

 * Browse to your working directory, and select the folder you created earlier (with enbseries.ini, etc).

 * Make sure that ENB Version is selected and is showing in the drop down box.

 * Click "Add" within the Palette tab Select the enbpalette.bmp from the working directory.

 * Now, your ENB is set up in ENB Manager. Make sure the Skyrim Directory (bottom right) is correct, and click Activate.

 * Open Skyrim Performance Monitor, and click Launch Skyrim (this launches Mod Organizer).

 * In the same way we installed SKSE in the previous guide (3), install the "SOD ENB - Data"

 * Check the box next to "SOD ENB - Data" to activate it.

 * Make sure SKSE is selected in the top right drop down box (Not Skyrim, or Skyrim Launcher), and click Run.

 * When skyrim starts, you should see text in the top left corner that indicates that the ENB is installed.

 * Check out how the ENB looks in game, and make sure you like it. Watch your FPS and other data shown from Skyrim Performance Monitor to ensure that it will run well. I recommend the following console commands to test an ENB:
 *     tcl - toggle clipping. Lets you move through objects to get around faster. This also freezes NPC movement.
 *     tgm - toggle god mode. Lets you sprint without using stamina and not get killed while you check out enemies.
 *     player.forceav speedmult 300 - changes your speed multiplier. 300 is usually fast enough to speed the process up, but not lag you out too badly on most systems.

 * If everything looks correct, and you're not getting major graphical bugs or errors, you can exit Skyrim and empty your working directory, so it is fresh for next time.

 * Congratulations, you now know how to install ENBs with ENB Manager and Mod Organizer. When you install an ENB, just pick your folder names in such a way that someone else could recognize them. We're all human, and we can all forget what we've done.

Now, I recommend installing a few mods. My mod list is in Post 1. Just add 5 or 6 texture mods and 5 or 6 functionality mods. Don't do the major ones, just something small. This will get you ready for the next post.

The next guide we'll do is Wrye Bash. It's really more simple than you think!

Bonus: I think that TES5Edit is pretty well covered in this video about cleaning by gopher. Check it out! I'll probably make my own guide last, because the only things gopher doesn't cover is the more advanced usage.

http://www.youtube.com/watch?v=fw3g_N1jcZQ

Just make sure you launch TES5EDIT from within Mod Organizer, or your installed mods will not show!