# This Week

This week we implemented a brush width menu that appears above the paint palette when the player is looking at it, and disappears when they look away. There are 3 width options to choose from for each colour.

However, we encountered the same issue for the width customisation as we did for the colour choices whereby altering the trail renderer also changes existing trails in the scene. We resolved this issue by using individual trail renderers for each trail width and of each colour. But, this caused the FPS to drop while testing and causes huge fps issues on the Quest.

In the session, we attempted installing the Oculus app on the desktop to try out Oculus Link for the Quest but found that it requires buying a new cable. Also, we tried sorting out our performance issues and have concluded that the trail renderers are causing the issue. We plan to reduce the amount of colours and possibly number of width options to solve this so that the total amount of trail renderers in the scene are low.

***

# Next Week

Our in-progress presentation is on the 12th March, 3 weeks from now. So, we will work towards implementing features and fixing issues to get our project to a stable point in time for the presentation date.

For next week:

* Use the profiler with Rift S to help optimise the FPS
* Create desert assets
* Work on curating word bank
* GDD
* Make new project and see if script issues persist