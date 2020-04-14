# This Week

This week we made progress on the menu system, adding the transition to gameplay scenes and an options menu.

We also researched into networking and the steps we would need to take to implement online multiplayer:

* Install Photon Unity Package.
* Register a Photon Server online - the free server can host up to 20 players at the same time.
* Connect the Photon plugin to the server. Run one instance as the server host and others as clients.
* Oculus Quest Avatars SDK does not work, therefore custom Avatars need to be implemented.
* All GameObjects with an Update function will include a Networked Game Object script that sends events to the Photon manager and updates the clients.
* Add the Photon Voice Chat Plugin from the Asset Store and configure it to work with the clients.

Lastly, we finished the creation and implementation of the final required assets - i.e. Blackboard, monitors.

***

# Next Week

For next week we will touch up and finish the environments and continue exploring networking details so that we can sufficiently explain how it will work in the presentation

We will also revamp the assets to add more details and make the environments more interesting and immersive.

Lastly, we will continue working on the menu system and scene, finishing the implementation and sorting out the problems we have encountered over the last week.