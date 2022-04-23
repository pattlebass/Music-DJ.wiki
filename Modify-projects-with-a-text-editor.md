# Modify projects with a text editor
If you wish to do time-consuming tasks, like adding a baseline, opening the project in a text editor might be helpful.

## Here's how to find the project
1. Click this button in the project list to open the folder containing all your projects.

![](https://i.imgur.com/oAaDMrQ.png)

2. Open the file with the editor of your choice.
3. That's it! You can now modify the file. Make sure you don't have this project open in MusicDJ.

## Understanding the format
In version `1.2.4-beta` and onwards, `.mdj` files are just JSON files with a different extension.

There is an array which contains 4 other arrays. Each array represents one instrument track, like this:

![](https://i.imgur.com/rb1QYaQ.png)

Every number in these arrays represents a sample, at a certain index:

![](https://i.imgur.com/52OHCUx.png) 

### Sample names and numbers
| Name | Number |
| -----| -------|
| Empty tile | 0 |
| **Introduction** |
| Groove 1 | 1 |
| Groove 2 | 2 |
| Salsa 1 | 3 |
| Salsa 2 | 4 |
| Reggae 1 | 5 |
| Reggae 2 | 6 |
| Techno 1 | 7 |
| Techno 2 | 8 |
| **Verse** |
| Groove 1 | 9 |
| Groove 2 | 10 |
| Salsa 1 | 11 |
| Salsa 2 | 12 |
| Reggae 1 | 13 |
| Reggae 2 | 14 |
| Techno 1 | 15 |
| Techno 2 | 16 |
| **Chorus** |
| Groove 1 | 17 |
| Groove 2 | 18 |
| Salsa 1 | 19 |
| Salsa 2 | 20 |
| Reggae 1 | 21 |
| Reggae 2 | 22 |
| Techno 1 | 23 |
| Techno 2 | 24 |
| **Solo** |
| Groove 1 | 25 |
| Groove 2 | 26 |
| Salsa 1 | 27 |
| Salsa 2 | 28 |
| Reggae 1 | 29 |
| Reggae 2 | 30 |
| Techno 1 | 31 |
| Techno 2 | 32 |