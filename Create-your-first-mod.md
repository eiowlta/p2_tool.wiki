# Prerequisites
Start by installing prerequisites. You need Node.js (or equivalent like Bun), Visual Studio Code (if you have a different editor that you prefer then that should work too). These instructions will assume very limited experience with coding and the command line. Follow these instructions to set up the pre-requisites: https://learn.microsoft.com/en-us/windows/dev-environment/javascript/nodejs-on-windows.

# Create a working directory
Arrange the files as follows: create a parent directory anywhere on your computer, for example name it `p2modding`, inside it place a clean original iso file for the game you want to mod, accepted files are the Japanese PSP version of Eternal Punishment, the Japanese PSP version of Innocent Sin, the NA PSP version of Innocent Sin, the EU PSP version of Innocent Sin. 

The following example will mod Eternal Punishment so we will name the original iso file `batsu.iso`. 
Download the P2 template folder from github (https://github.com/eiowlta/p2ep_template) and place the template folder inside the p2modding folder. 

# Test the tool
Open Visual Studio Code. 
Select File - Open Folder and select the p2modding folder. 
Select terminal - New terminal. 
Install the toolset by typing:
`npm install --global p2_tools`

If something goes wrong, type `rm -r build` to delete your last attempt at making a build.

In the terminal, type `p2_modtool "location of original iso file" "location of the mod you want to use" --output build - iso_output`
If you placed the template folder in the same parent directory alongside the original iso then the command is as follows:
`p2_modtool .\batsu.iso .\p2ep_template\ --output build --iso_output modded.iso`

The modded iso will be placed in the parent directory. The original ISO will be left unaffected. 
If you have arranged your files differently: 
instead of `.\batsu.iso` type in the path to your clean iso file, 
next instead of `.\p2ep_template\` type in the path to your mod, 
the next part `--output build --iso_output` instructs the tool to create a new iso, 
and finally the last part `modded.iso` names the output file. 

Test if the tool by using the original japanese EP iso as the source and the ep_template as the mod. If the new iso runs and displays English text (but some ui elements will remain in japanese since the tools are still in beta) then the tool is set up correctly and you can now replace images and text in the template to mod the game.  See the table of contents of the template for detailed information about the files you can modify.

# Create a simple mod
In the following example we will create a simple mod that renames "Nova Kaiser" to "Nova Seizer", since the japanese sound is ノヴァサイザー and that is as close a guess as any as to what the devs actually meant by this strange skill name .

In Visual Studio Code, click the search function on the left hand toolbar and search for "Nova Kaiser". You get three results. 
You only ever need to edit msg files if you are replacing text so ignore the others and open up eboot\strings\skill.msg and rename the skill, save the file. Next open up the mod.json file in the template directory.
The file should look like this:
{
  "name": "P2EP_translation",
  "game": "ep",
  "locale": "en",
  "isoLocale": "jp",
  "ebootPath": "PSP_GAME/SYSDIR/EBOOT.BIN",
  "symname": ".ppsspp-symbols.sym",
  "asmOrder": ["symbols.js"],
  "delete": ["PSP_GAME/INSDIR"]
}
In the first field, give a name to your mod, for example "novaseizer", we are modding eternal punishment so we keep "ep" in the second field, for innocent sin we would write "is". We are translating the game to english so we type in "en" into locale. We are using the japanese iso as our base so we pick "jp" for the isoLocale. If we were modding the NA version of IS for example then the isoLocale would be "en". The last four lines do not need to be edited at all. 

Now that your mod is ready you are going to build a new iso that includes your changes.
Open up the terminal in visual studio code and type
`p2_modtool .\batsu.iso .\p2ep_template\ --output build --iso_output mymod.iso`

You should now find a new iso file in your p2modding folder called mymod.iso. Open up the file in ppsspp and check what Tatsuya's signature skill is called. If it was renamed to Nova Seizer then you've succeeded.

# Translation mods
If you are doing a full translation rather than modifying a file then you should declare your new locale in the mod.json file. If you are translating the game to Spanish you could fill out the file like this:
{
  "name": "P2EP_Spanish_translation",
  "game": "ep",
  "locale": "es",
  "isoLocale": "jp",
  "ebootPath": "PSP_GAME/SYSDIR/EBOOT.BIN",
  "symname": ".ppsspp-symbols.sym",
  "asmOrder": ["symbols.js"],
  "delete": ["PSP_GAME/INSDIR"]
}

For a full translation mod you'll need to change almost every file, check the table of contents for details about what you do and don't need to change. You always have to use the japanese eternal punishment iso as your input file, you cannot use an english patched iso as the base. For Innocent Sin you can use the English versions. 
