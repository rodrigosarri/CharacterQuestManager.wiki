# Panel

## In the file
`/CharacterQuestManager/engine/labels/PanelLabel.rpy`

### Changing the background color

To modify the background color, you must use the variable: `$ configPanel` and use the method `setColor` sending one of the available colors as a parameter.

* `$ configPanel.setColor("color")`<br>
Example of how to change the background color

## The current colors available are: 

* anakiwa
* caribbean_green
* electric_violet
* guardsman_red
* limeade
* lipstick
* pacific_blue
* rio_grande
* science_blue
* tenn

You will find in this same file commented examples of how to use it to modify the background color, have fun.

**NOTE:** _Some of these colors have not yet been completely themed, this will be developed in a next release. Keep in mind that this is a free feature and is slowly being developed._

### Changing the title of tabs

Using the variable `$ configPanel` and the method `setTitleCharacters` You use it to change the title of the Characters tab and with the method `setTitleQuest` you use it to change the title of the Quest Log tab:

* `$ configPanel.setTitleCharacters("New Title")`<br>
Example of how to change the title of Characters

* `$ configPanel.setTitleQuest("New Title")`<br>
Example of how to change the Quest Log title

