# First Bit of Progress

Created scriptable objects scripts for the game board and the tiles that make them up. The use of scriptable objects is heavily inspired by [Ryan Hipple's 2017 Unite Austin talk](https://www.youtube.com/watch?v=raQ3iHhE_Kk). 

My coding practice with most projects is to keep things as modular and independent as possible. With just a two scriptable objects, tiles can be created on the fly from prefabs, and boards can use them by default. In fact, with the current implementation it is possible to take advantage of board assets list of tile assets to affect the occurrence rate of specific tiles by adding or removing the number of a certain tile.

For a little bit of flair, I imported the DOTween package to add a "loading jump" tween animation when the board spawns.