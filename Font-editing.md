If you are translating the game to a language that requires special characters you need to add those characters to the font folder in the template.
Here you can find 3 png image files that contain the font. Open them up in an image editing program. For example, I use piskel since it will nicely create a grid for you so you can see where the field for each letter is. Find an empty slot, for example after Z and draw your custom characters. 

![font_small (1)](https://github.com/user-attachments/assets/ba7f3638-6c98-4996-a0df-f318974d6c27)

In the font_small file you need to add an upper case and lower case version of your letter in a tall and narrow font that's used in some ui elements. In the font0 you should add a normal upper case version of your letter and in font1 you can add the normal lower case letter. You do not have to separate upper and lower case letters like this in font1 and font0 but it will make things easier for you to remember if they are grouped with the other upper and lower case letters in the latin alphabet. 

In the following example we will add support for three germanic characters ü ä ö. We draw our three custom characters in font_small.png after Z and z.

![font_small (2)](https://github.com/user-attachments/assets/83543056-fdd2-4b1b-b993-2e1c0cd3c10c)

Then we open font_info_small.json and search in the file for Z. We get 2 results, upper and lower case. The first one is upper case. The entry looks like this:
    {
        "char": "Z",
        "left": 3,
        "width": 6
    },

After this we copy in three more entries and modify them. Put the character in the first field, in the second field write in how many empty pixels there were on the left side of the character that you drew and in the third field count how many pixels wide your drawing is, then add 1 pixel margin. This is necessary to make the variable width font function correctly, it is not needed for monospaced scripts like Korean and Chinese. With my drawings, my file now has these entries, if your characters were wider or closer to the left border then your entries will be different.

    {
        "char": "Z",
        "left": 3,
        "width": 6
    },
    {
        "char": "Ü",
        "left": 3,
        "width": 6
    },
    {
        "char": "Ä",
        "left": 3,
        "width": 6
    },
    {
        "char": "Ö",
        "left": 3,
        "width": 6
    },
    {
        "char": "a",
        "left": 3,
        "width": 6
    },

Paste in your entries into the lower case portion of the file too.
Next you will do the same thing for the normal font in font0 and font1. Draw your characters and then update font_info.json in both the upper and lower case part of the file. Here's my upper case example:

{"char":"Z","left":2,"width":12},{"char":"Ü","left":3,"width":12},{"char":"Ä","left":3,"width":11},{"char":"Ö","left":2,"width":12}{"char":"a","left":4,"width":10},

You can now use your custom characters to translate the text of the game, the text in found in the text folder and the strings and subs folders in eboot. 