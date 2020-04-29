# This Week

This week we have decided to fix the frame rate issue by creating our own trail so we are researching into how to approach it and where to begin.

A custom trail rendering method using an emitted "invisible" particle and a trail behind is was found a suitable replacement to the default trail system. It would eliminate the FPS issues and allow for multiple colours to be used seamlessly. 

Also, we have formed environments using the assets we had created and started work on new assets for additional themes.

***

# Next Week

Next week is the progress presentation so we will prepare a demo/showcase of our project.

For next week, we will implement:

* The word shower/wall (add more words for each theme and separate into similarity & randomly select similar words to display on a wall)
* A menu system to transition to gameplay scene (play game -> select theme/environment, options, quit)
* Word guessing & scoring (in-game button to press that moves onto next round, score based on the time remaining)
* Round system & timer (multiple rounds with a set time each round - correct guess moves onto next round & gives points, not guessing correctly in the set time moves onto next round and gives no points)

We will also continue work on implementing our own trail system but it does not need to be ready for next week. We at least have access to our current system using Unity's trail renderer to show and discuss its issues while still progressing with our own trails.