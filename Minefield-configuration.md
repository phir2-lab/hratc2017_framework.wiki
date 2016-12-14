#Minefield
The teams can change the minefield in order to achieve a higher degree of difficulty and similarity of the real environment. On the "launch" folder, there is a file called "world-park.launch" with the parameters of the scenario. 

There are three options of scenarios: <br />
- **Flat minefield**: this minefield is totally flat, there is no ripples or holes. It is the easiest minefield available in the simulation, and the robot will not jump while it moves;<br />
- **Soft wavy minefield**: this minefield has some soft ripples. It is a little more similar to the real environment, and more difficult than the flat one;<br />
- **Hard wavy minefield**: this is the hardest minefield available in the simulation. The aim of this one is to test your code in the worst scenario.<br /><br />
![](https://github.com/ras-sight/hratc2017_framework/raw/master/description/worlds/preview_minefields.png)<br />

To set the type of the scenario to be used, open the file "world-park.launch" and uncomment the line associated with the chosen scenario: 

`<!-- Set the type of terrain-->`<br />
`<!--  <arg name="world" default="$(find hratc2017_framework)/description/worlds/flatMinefield.world" />-->`<br />
`<arg name="world" default="$(find hratc2017_framework)/description/worlds/softWavyMinefield.world" />`<br />
`<!--  <arg name="world" default="$(find hratc2017_framework)/description/worlds/hardWavyMinefield.world" />-->`

In the example above, the chosen scenario is the soft wavy minefield.

Note that the initial pose of the robot and the obstacles positions remain the same in all scenarios. 