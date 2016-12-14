#Minefield
The teams can change the minefield in order to achieve a higher degree of difficulty and similarity of the real environment. On the "hratc2017_framework" there is a file that swaps the minefield in a easy way. To switch, follow the steps: 

`$cd ~/hratc2017_workspace/src/hratc2017_framework/settings` <br />
`$./Change_Minefield`

When you execute this file, it will ask you which minefield do you want. The options are: <br />
1 - Flat minefield: this minefield is totally flat, there is no ripples or holes. It is the easier minefield, and the robot will not jump while it moves;<br />
2 - Soft wavy minefield: this minefield has some soft ripples, and the aim is propose a little more difficult minefield and almost similar to the real environment;<br />
3 - Hard wavy minefield: this is the hardest minefield, and the aim of this one is test your code in the worst scenario.<br /><br />
![](https://github.com/ras-sight/hratc2017_framework/raw/master/description/worlds/preview_minefields.png)<br />
Still, it is necessary that the framework is closed to change the minefield. Go to the address previously presented, run it, and choose your option. Then execute the framework normally.<br />
It is important to enforce that the initial position of the robot and the obstacles positions remains equal to all minefield. The only change is on the minefield, and nothing else that is on it.