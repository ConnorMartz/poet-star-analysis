Welcome to the Astronomy Codes Section! Here you will find all of my codes I created over the summer for the POET Mission :) Lets go over each file!

## POET Background Code
This code contains a bunch of 'background' information and procedures. Its the notebook I used to test fits files, characterize the camera behavior, explore darks, and analyze the results of several camera tests performed over the summer. Within each section, there are comments that expalin the goal of each code snippet. 

## POET Starter Code
This was my original file where I began to create the code for the balloon launch in Timmins. It's called the starter code because it contains a bit more information than just the launch code does, as it helped me break the code down. Still a useful code, as it contains more test for the DAO Star finder section, as well as the code Noel had written over the winter before I started (he never got to test the code, but it was helpful to see his logic and work off of that to refine it!). 

## POET_astro_code
This is the code file for the balloon launch. I cleaned up the Poet Starter code file and removed some things that weren't needed in the launch code. It has less explanation of my steps as a result, so if you're confused I reccomend checking either the POET Starter code or the Star Finding Testing.

## Star Finding Testing
This code file was predominantly used to test the star finding part of my code, as this is where I was having issues for awhile. After the star finding, it also includes some of Ali's code for the light curves that he breifly worked on. I ended up adapting some of this, but mainly following the Collibri Photometry pipeline to create our light curves. Stan preferred not to have different codes/methods of performing the same tasks, hence why we didn't end up using this part of the code much for the balloon launch. However, it is still useful code to approach problems, so I kept it in this file.

I hope this helps! I usually have alot of comments, and I made sure to include docstrings on all functions, so things should be easy-ish to follow.

-Abilene 