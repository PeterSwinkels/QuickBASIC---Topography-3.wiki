Topography is a program I originally wrote back in 1997 using Quick Basic 4.5. It allows the user to practice his/her topographical knowledge. While the program's functionality has remained almost completely unchanged the underlying code has almost completely been rewritten for clarity and in order to fix bugs.


The program supports multiple languages. Code page 437 should be active for the proper representation of special characters (extended ASCII codes 128-255). Languages can be added relatively easy by copying and modifying existing files. However be careful not to change a file's layout and make sure the editor used saves special characters in a manner suitable for display using the afore mentioned code page 437. Language specific files each have an extension matching the abbreviation for their respective language. Files not needed by the user can be safely removed. The file .\DATA\LNGUAGES.DAT should be updated when adding/removing language files.

Topo3Txt.bas is a utility which can be found in this repository. It can convert files containing text with special characters to files in which special characters have been converted to codes which can easily be modified. This utiliy can convert these files back again to text containing special characters.

The title file is a text file with each line representing a row of tiles. Each tile is defined as a single hexadecimal digit representing it's color. With the exception of color index 0x05 (redefined as a shade of blue by the program) the default VGA palette is used.

The program comes with several maps. Each map has several plain text language specific files containing the names of its locations. The position and type of location (capital/city/mountain(s)/ocean or sea/volcano) and whether its name is plural or single is stored in the file .\DATA\LOCATNS.DAT. These locations are grouped by their respective maps. These files can be modified using a text editor. However, the order and number of location entries must match those in the language specific files containing the locations' names. Topography is designed to support a total of 100 locations. If more are desired the program's code should be modified. Arrays in Quick Basic cannot be larger than 64 kb!

The image files contain standard VGA (640x480x16) data meant to be loaded into an integer array using the BLOAD statement and drawn onto the screen using the PUT statement. The files with the *.msk extention are image masks.

NOTES:
-Even if you don't care for the program itself, it provides a reasonable demonstration of how to use the mouse in your Quick Basic programs.

-The maps are pretty sketchy, not recommended for seriously learning topography.

Quickstart guide:
1. Install QuickBASIC 4.5 if required.

2. Extract Topo3.bas and all the other files to a directory.

3. Load QuickBASIC 4.5 using the "QB.EXE /ah /l" command.

4. Load the Topo3.bas source file.

5. Change the default directory to where Topo3.bas and the data files are.

6. Press the F5 key to start the program.
