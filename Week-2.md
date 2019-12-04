# This Week
Last week we set tasks within the team to better understand the feasibility of some of our systems and the project as a whole.

1. Initial drawing/painting mechanics - using hand position in Unity VR to create a trail




2. Researching Unity VR networking - if feasible could be implemented to allow multiple players to see the drawing at different angles

Research Findings:
There are many ways to do networking in VR, but for the Oculus Quest it is more difficult as the platform has different specifications than other VR headsets due to its remote connectivity. One feasible and working way is to use a Unity plug-in called Photon (or PUN).

Using Photon PUN - Photon is free and sets up a server for up to 20 players local multiplayer. The only thing that needs to be done is to create an account, state the fact that we are creating an app and they would provide a unique AppID which can be used to connect to the plug-in inside of Unity and it is all ready to go. From then what's called "rooms" that others can join can be created. So for example, if it is set up correctly, one device hosts the server, and the other clients connect to the shared Unity level inside the server.

The way Photon works is different to Unity as it uses Avatars as the players and networking GameObject instead of GameObject and has some Photon specific code to update everything but generally, the other logic is the same as normal Unity.
The only unique thing is, a script is needed that allows to set up the multiplayer (plenty of tutorials and documentation) as shown here https://doc.photonengine.com/en-us/pun/current/getting-started/pun-intro or simply just YouTube tutorial series like https://www.youtube.com/watch?v=fbk_SIhbjDc  (creating a room), https://www.youtube.com/watch?v=Er0eqEbbQqg&t=1s (using avatars/ game objects in a room)
A good example of all of this working together is a complete Unity project (game) similar to a sample project that the team can look at and see how it is done. Link: https://github.com/quintesse/PlayoVR

Another thing to note, Oculus Avatars SDK does not work on Quest.

3. Researching similarly social VR games (one player in VR while others interact outside of VR) - what works well/how is it already being done




4. Looking into models/ word banks and the possibility of physics interactions for the models (additional gamemode using items instead of drawing)




***

We have also begun preparation on the Pre-production planning folder and broken it down into it's key components:
* Define production roles within team
* Define chosen route of technical realisation (consider talents we bring & want to develop)
* Production timeline
* Risk assessment
* Contingency plans
* List of assets produced/sourced
* Early prototyping (set scope and justify technologies)

***

# Next Week

For next week we will be preparing for the pitch presentation by splitting it into what is detailed in the assignment spec:

* Pitch Concept - General rundown, mechanics, interactivity

* Example reference materials chosen as influences

* Design work

* Production Planning Folder (using our list as a guide)

* Prepare footage of prototype testing to include