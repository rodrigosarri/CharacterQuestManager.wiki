# Characters

## In the file
`/CharacterQuestManager/engine/labels/CharactersLabel.rpy`

## Changing character stat titles

Using the `$ mountCharacter` variable and using the `setStatusTitle` method, you can change the title of the statistics, sending as a parameter which statistic you want to change the title and the new title.

* `$ mountCharacter.setStatusTitle("relationship", "Love")`<br>
Example of how to change the relationship title

### It has 12 different types of statistics

* awareness
* charisma
* charm
* corruption
* fitness
* knowledge
* libido
* relationship
* respect
* sluttiness
* strength
* submission

## Adding a character

To add a character you must use the `$mountCharacter` variable and using the `addChar` method sending with the mandatory parameters name and description of the characters.

Parameters such as profile picture, character's internal photo, stats and whether the character is active or inactive are optional.

**NOTE:** _Any character added that is not configured that is inactive will automatically be configured as active._

### Example of adding a simple character
`$ mountCharacter.addChar("Name", "Description up to 570 characters")`

### Adding a character with profile pictures and internal image

```Ren'Py
$ mountCharacter.addChar(
    "Name of your character",
    "A simple description of a fictional character",
    "path/to/image/profile_pic.png",
    "path/to/image/image_of_char.png",
)
```

### Adding a character with name, description, images and statistics

The statistics must be sent with the statistic name as a key and sending the values: current and maximum value within this statistic so that the percentage of the icon of this statistic is generated.

```Ren'Py
$ mountCharacter.addChar(
    "Name",
    "Lorem Ipsum is simply dummy text of the printing and typesetting industry",
    "path/to/image/profile_pic.png",
    "path/to/image/image_of_char.png",
    {
        "strength": {
            "current": 0,
            "max": 120
        },
        "charm": {
            "current": 25,
            "max": 50
        }
    }
)
```

In this example we added the strength and charm stats for this character. Each character can receive one or more stats or even the twelve available stats.

### Adding a character, but inactivating it so it doesn't show up in both character and quest listings

```Ren'Py
$ mountCharacter.addChar(
    "Name",
    "Lorem Ipsum is simply dummy text of the printing and typesetting industry",
    "path/to/image/profile_pic.png",
    "path/to/image/image_of_char.png",
    {
        "strength": {
            "current": 0,
            "max": 120
        },
        "charm": {
            "current": 25,
            "max": 50
        }
    },
    False # By sending this parameter as False, you inactivate the character
)
```

### Setting or resetting a statistic value

After assigning one or more stats to a character, you can set the current value of that stat using the `setStats` method send as parameter which statistic you want to send a value and the value.

For example:
`$ mountCharacter.getCharByName("James").setStats("strength", 50)`

You can also use your character's name in lower case and the method will keep working
`$ mountCharacter.getCharByName("james").setStats("strength", 50)`

And if your character has a name and surname, you can also use it like this:
`$ mountCharacter.getCharByName("James Smith").setStats("strength", 50)`
`$ mountCharacter.getCharByName("jamessmith").setStats("strength", 50)`

### Adding value to character stats

To increase the current value of a character's stat, the `addStats` method is used, for example, when a character performs a certain action and gains as a reward the increase in this stat.

It is necessary to send via parameter which is the affected statistic and the value in the sequence

`$ mountCharacter.getCharByName("Emma").addStats("relationship", 30)`

In this example, the character Emma's relationship statistic is being incremented by 30 points, that is, if Emma started the relationship at 10, she now has 40.

### Subtracting values from a statistic

To subtract the value of a statistic, use the `subStats` method and send, in the same way as to add, which statistic you want to subtract and which value.

### Adding stats after character creation

If you want a character to start with no stats being displayed and later gain statics display, you can add them later using the `setAllStats` method and informing which stats you want the character to have and the initial and maximum values.

In this example, Jenny started with no stats and after a certain amount of time or some action was added a Fitness stat for her.

```Ren'Py
$ mountCharacter.getCharByName("Jenny").setAllStats({
    "fitness": {
        "current": 30,
        "max": 90
    },
})
```

**NOTE:** _You can also find these examples in that same mentioned file._
