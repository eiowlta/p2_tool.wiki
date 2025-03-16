Image files can be found in the cpk. 
To edit an image open the png up in an image editing program. 
For example, I use Piskel since it nicely sets up grids in the image.
Replace the original png with your edited image and build the iso. 

If the file you want to edit is in gim format, check the table of contents to see if you actually need to edit it or if its a graphic without any text in it. 

You can use the toolset to extract a png version of the file if needed. 
Open up your modding parent directory in Visual studio code, open the terminal and type:
`p2_modtool extractAll .\batsu.iso --output .\extraction --game ep --locale jp`
This assumes you have placed your source iso in your parent directory, if you have placed it inside the p2ep_template folder you should type:
`p2_modtool extractAll .\p2ep_template-main\batsu.iso --output .\extraction --game ep --locale jp`

This will create a folder in your parent directory called extraction, it should look very similar to the template but you should be able to find all gim files with corresponding png files in there by navigating to:
\PSP_GAME\USRDIR\pack\P2PT_ALL.cpk$
Find the images that lacked png files in the template and copy them over to their folders and you can start editing them. 