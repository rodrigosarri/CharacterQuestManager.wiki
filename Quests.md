# Quests

## In the file
`/CharacterQuestManager/engine/labels/QuestsLabel.rpy`

## Setting the status of your quests

There are currently five types of statuses you can use in your quests:

* new
* done
* inProgress
* underDev
* close

These are the default statuses, however, if you don't want to use all these statuses, you can configure them using the `$ mountQuest` variable through the method: `setStatusQuest`, sending as a parameter which status you want to use, for example, if you want to use only the new, done and close statuses, you must configure it like this:

```Ren'Py
$ mountQuest.setStatusQuest([
    "new",
    "done",
    "close"
])
```

## Changing the quest status title

If you want, you can also change the title of the quests using the `setQuestTitle` method, informing as a parameter which quest you want to change the title and the new title.

`$ mountQuest.setQuestTitle("new", "Start")`

Now the title **New** is **Start** of quests.

## Adding a new quest

To add a new quest, the `addQuest` method is used, in which the parameters of which character is that quest, title, description and quest status are mandatory

### Example of how to build a simple quest

```Ren'Py
$ mountQuest.addQuest(
    mountCharacter.getCharByName("Emma"), # Character
    "First quest finished", # Title
    "It is a long established fact that a reader will be distracted by the readable content of a page when looking at its layout..", # Description
    "done", # Status
)
```

### Example of building a quest by adding a tip or warning

```
$ mountQuest.addQuest(
    mountCharacter.getCharByName("Emma"),
    "Second quest finished",
    "It is a long established fact that a reader will be distracted by the readable content of a page when looking at its layout..",
    "done",
    "You've reached the maximum in this quest, wait for updates", # hint or warning
)
```

### Example of how to build a quest using the progress system

The progression system works with starting (current) values and maximum values as well as character stats. However, its mechanics are different, as the progression has only five items, the total value is divided into five parts, for the character to see that the progress "is going" it is necessary that the current points are greater than or equal to one part, for example:

Considering the total value of 100, each part has a value of 20, if the character's current score is 19, he will not have any parts filled. If the score is 39, the character will only have 1 part filled, if it has 40, it will have two parts filled.

```Ren'Py
$ mountQuest.addQuest(
    mountCharacter.getCharByName("Emma"),
    "Third quest",
    "It is a long established fact that a reader will be distracted by the readable content of a page when looking at its layout..",
    "inProgress",
    "You must finish another quest first",
    {
        "current": 100,
        "max": 20
    },
)
```

### Quest example adding a place

Adding a place is additional information for your player, allowing them to look in that place to start or progress that quest

```Ren'Py
$ mountQuest.addQuest(
    mountCharacter.getCharByName("Emma"),
    "Fourth quest",
    "It is a long established fact that a reader will be distracted by the readable content of a page when looking at its layout..",
    "inProgress",
    "You must finish another quest first",
    {
        "current": 100,
        "max": 40
    },
    "At home" # Place
)
```

**NOTE:** _For now, place has no direct connection with the places you already use in the game, being just an informative item. But in the future, who knows..._

### Adding a hint or warning after the quest already created

If you need to add a hint or warning for the player in a certain quest that started without that hint or warning, you can do it with the method: `setHint`

`$ mountQuest.getQuestObjectByChar("Emma")[3].setHint("These things happen =(")`

In this example, I am adding a warning in the fourth quest [3] of the character Emma

### Incrementing a value in the progress system

You can increment progression values as the player performs some actions using the `addProgress` method

_This part is still a little tricky to understand how it works for non-programmers (I'm still thinking about improving this in the future). Be patient_

`$ mountQuest.getQuestObjectByChar("Emma")[0].addProgress(72)`

In this example, I am incrementing the progress value of Emma's first quest `[0]` by 72

### Decreasinga value in the progress system

In case the player has taken a bad action and you need to subtract a value from the progression system, you can do it using the `subProgress` method

_Like adding a value, decreasing a value isn't the best way yet, but I'll find a better way._

`$ mountQuest.getQuestObjectByChar("Emma")[1].subProgress(24)`

In this example I am subtracting the value of 24 from the second quest `[1]` of the character Emma

### Configuring the progress system after creating the quest

If for some reason the quest started without the progression system and you need to add it, you can do it using the `setProgress` method

```Ren'Py
$ mountQuest.getQuestObjectByChar("Emma")[2].setProgress({ # Adding progress to a quest that started without in the third quest [2]
    "current": 1, # If the current value is not informed, the current will be zero
    "max": 10     # If the maximum value is not informed, the maximum value is 100
})
```

In this example I am adding (or resetting) the progression system for Emma's third quest `[2]`.

### Adding a place after creating the quest

It is possible to add a place to a quest after it has already been created using the `setPlace` method

`$ mountQuest.getQuestObjectByChar("Emma")[2].setPlace("At work")`

In this example I added the place of work in the third quest `[2]` of the character Emma
