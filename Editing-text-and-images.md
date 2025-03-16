# Editing from the template
If you are editing EP the full English script can be found in the template. 
Open the template folder in a text editor and search the text you want to edit and overwrite it.

If you want the Japanese script then you need to extract it first.

If you want to edit images, the files can be found in the cpk folder. 
To edit an image open the png up in an image editing program. 
For example, I use Piskel since it nicely sets up grids in the image.
Replace the original png with your edited image and build the iso. 

If the image file you want to edit is in gim format, check the table of contents to see if you actually need to edit it or if its a graphic without any text in it. 

# Extractions
If you need the Japanese script or a png version of a gim file you can extract them from the Japanese iso.

Open up your modding parent directory in Visual studio code, open the terminal and type:
`p2_modtool extractAll .\batsu.iso --output .\extraction --game ep --locale jp`

This assumes you have placed your source iso in your parent directory, if you have placed it inside the p2ep_template folder you should type:
`p2_modtool extractAll .\p2ep_template\batsu.iso --output .\extraction --game ep --locale jp`

If you are extracting images from Innocent Sin then you have to direct the tool to the location of your innocent sin iso file, declare that the game as "is" and that the locale is "en" if you are using the English version, finally declare if you have a European or North American iso (us or eu).

In this example line you have named your iso "innocentsin.iso" and placed it in the parent directory and you have the European version of the English release:
`p2_modtool extractAll .\innocentsin.iso --output .\extraction --game is --locale en --variant eu`

This will create a folder in your parent directory called extraction, it should look very similar to the template but you should be able to find all gim files with corresponding png files in there by navigating to:
\PSP_GAME\USRDIR\pack\P2PT_ALL.cpk$
Find the images that lacked png files in the template and copy them over to their folders and you can start editing them. 

This method extracts everything from the game so you will also get the Japanese script of eternal punishment or the complete English script of Innocent Sin in the event.bin$ folder. 