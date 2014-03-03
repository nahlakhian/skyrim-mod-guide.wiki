The first thing I want to talk about is installation locations. If you have UAC (User account control) in Windows, you should not install Skyrim in the Program Files directory. You should create a new folder elsewhere. Many people use C:/Games/Skyrim, or install on a second drive. Windows will interfere with some Skyrim utilities that use .dll files. If it's working now, it's easier to set everything up correctly so you don't have to reinstall everything later.

So, Skyrim is outside of Program Files, where should you download mods to on your PC? Personal advice is making a folder that is separate from your normal Downloads folder. Typically, I save the downloaded mods original .zip/.rar/.7z files that I download so that if I need to reinstall, I don't have to deal with the nexus for 3 days straight! Mine is "C:/Skyrim Mod Archives/". (Archives being the general term for .zip/.rar, etc.) Within your mod folder, I recommend a "Working Directory folder for repacking mods that aren't packaged correctly (so, "/Skyrim Mod Archives/Working Directory/")

Now, we're also installing a number of programs that interact with Skyrim and it's mods. Most should not be installed into the Skyrim directory. I'll note which ones do below. Mine is "C:/Skyrim Utilities/". Within this folder, I also have a Skyrim Utilities Archives folder, so it doesn't get mixed in with my mods. I also recommend having a "Working Directory" within Skyrim Utilities Archives (so, "/Skyrim Utilities/Skyrim Utility Archives/Working Directory/"). This is for unzipping installers. Keep the archive(zip/rar/7z) that's in your archives folder, but delete the installation files from this "Working Directory" after installing these files so it is fresh for the next time you need it.

During this guide, I will assume you are using my file structure, so adapt it to yours if yours is different.

It is important for the "/Skyrim Utilities/" folder to be on the same hard drive as Skyrim. It is where the game will be loading you mods from.

While I'm talking about these folders, I have a recommendation. If you're using the folder setup I am, you're a bit scattered on your hard drive. You want to be able to access these files easily, right? Favorite these folders! If you look at windows explorer windows or download location windows, there is a Favorites section on the left. You can drag a folder to the favorites, and it won't be moved. It's just adding a shortcut so you can easily access it from most of the windows you'll be using. In my Favorites, I have:

 * Skyrim Game Folder
 * Skyrim Mod Archives
 * Skyrim Utilities
 * Skyrim My Games (My Documents/My Games/Skyrim/) - There are log files stored here for Papyrus, should you need to troubleshoot.

Quick Review:

If you're putting everything in C:/, this is what the relevant folders would be like. Items in italics should be in your favorites menu. (My Games is not listed here, as it will be created by the actual Skyrim game in it's predefined location, but it should still be in favorites, as listed above.)

    Games
        Skyrim (Game Installation Folder)
    Skyrim Mod Archives
        Working Directory
    Skyrim Utilities
        Working Directory

Installation Order:

If you are doing a fresh Skyrim install, run the game once to initialize data before beginning the process.

 * Mod Organizer

        Manually download the archive into the "Skyrim Utilities/Skyrim Utilities Archives/" folder.
        Install the program into the "Skyrim Utilities" folder.

 * BOSS

        This is one of the exceptions! Download the archive into the "/Skyrim Utilities/Skyrim Utilities Archives/" folder.
        HOWEVER, install this program into your Skyrim game folder, in a subfolder called BOSS. ("/Skyrim/BOSS/")

 * BOSS Userlist Manager (BUM)

        Manually download the archive into the "/Skyrim Utilities/Skyrim Utilities Archives/" folder.
        Install the program into the "/Skyrim Utilities/" folder.

 * TES5Edit

        Manually download the archive into the "/Skyrim Utilities/Skyrim Utilities Archives/" folder.
        Install the program into the "/Skyrim Utilities/" folder.

 * Automation Tools for TES5Edit

        Manually download the archive into the "/Skyrim Utilities/Skyrim Utilities Archives/" folder.
        Place the included Edit Scripts folder in the folder with TES5Edit.exe, merging it with the existing Edit Scripts folder.

 * ENB Manager and Changer

        Manually download the archive into the "/Skyrim Utilities/Skyrim Utilities Archives/" folder.
        Create a folder within "/Skyrim Utilities/" called "ENB Manager" (so "/Skyrim Utilities/ENB Manager/")
        Extract the file ENB_Manager.jar into the "/Skyrim Utilities/ENB Manager/" folder.
        Execute the file, so it initializes the folders it needs (ENB Configs and ENB Versions)

 * SkyProc Unified Manager (SUM) - This is a mod, but there are additional steps to be performed after it is installed.

        Manually download into the "/Skyrim Mod Archives/" folder.

 * SKSE - This is a fun one. It's a mod, but it has a base directory component. There is a .dll and a .exe that go into the Skyrim base directory, not in data.

        Manually download into the "/Skyrim Mod Archives/" folder.
        Open the archive, and extract the contents of the "skse_1_07_00" folder into "/Skyrim Mod Archives/Working Directory/"
        Right click the "Data" folder.
        Select "Add to Archive..."
        Name the Archive "SKSE Data - No EXE or DLL"
        Copy the new archive you've created ("SKSE Data - No EXE or DLL") into the parent directory ("/Skyrim Mod Archives/"). You will install when you're installing mods.
        Extract the following files into your Skyrim game folder ("C:/Games/Skyrim"): (The other files are simply readmes, which you do not need.)
            skse_steam_loader.dll
            skse_loader.exe
            skse_1_9_32.dll

 * ENBSeries

        Download the version that your preferred ENB preset is designed to use. I prefer to use v0.251 and only change it to an older version unless it produces errors or crashes.
        Open the archive.
        Open the Wrapper Version folder in the archive. (Wrapper is automated)
        Extract the contents of this folder into your Working Directory ("/Skyrim Mod Archives/Working Directory/").
        Open your "/Skyrim Utilities/ENB Manager/ENB Versions"
        Create a folder with the same name of the version of ENB you just installed. For example: if the version is v0.251, I call the folder 251.
        Copy the contents of your Working Directory (which is from the Wrapper Version folder of the Archive).
        You may exclude the following files, as they are not required:
            _sample_enbraindrops (folder)
            readme_en.txt
            ParallaxMod.txt
            license_ru.txt
            license_en.txt
            INSTALL.txt
            FixForBrightObjects.txt
            enblensmask.png (this is just a sample)

 * Skyrim Performance Monitor

        Manually download the archive into the "Skyrim Utilities/Skyrim Utilities Archives/" folder.
        Extract the contents of this folder into your Working Directory ("/Skyrim Utilities/Working Directory/").
        Install "SlimDX Runtime .NET 2.0 (January 2012).msi" You don't need to specify the directory.
        Install "Setup.msi" into the "Skyrim Utilities" folder.

 * Wrye Bash

        Manually download the archive into the "/Skyrim Utilities/Skyrim Utilities Archives/" folder.
        Install into your Skyrim game folder ("C:/Games/Skyrim/Wrye Bash")
