# Case Study

## The tool programmer

Imagine you are a programmer over the course of the years you programmed several tools useful in your daily life.

For example :

**A meeting note taking tool :** Every time you meet someone you take some notes and you join those notes to a contact from your contact book

**A picture to event tool :** You can select some picture you own and assign them to a specific event for example "My travel to Dubai"

**A sketch tool :** Allowing to quickly draw some sketches and save them

**A travel diary tool :** Allowing to pin location you traveled and join a picture of a local monument


Assuming these 4 little software are working fine. They might have been done in different programming language.

Each of those program are using different tables in a local database (silos)

Now let's imagine you would like to write a piece of software to "star" important elements you need to followup on.

Whether is as sketch made with the sketch tool, a meeting note or a monument picture, in short anything from the tools made so far. In fact we will need to add a "is starred" field on every relevant data.

Assuming all past application are using different data structures it will require to modify every single past software in order to be able to use this feature. The work required is proportional to the number of compatible elements. As 
This complexity barrier is usually preventing the programmer to make previous and new software working in concert

In order hand if all tools are using a datagraph instead of specific data structure, it is very simple to create one single data logic working with ALL entities defined in the  datagraph



Example with the meeting note taking tool

e1 → is a → meeting event

n1 → is a → note

n1 → concerns → e1

(n1 a stored note, concern a meeting e1)

Then the "star tool" can add new concept in the datagraph

"My starred collection" 
"is starred in"
An then you can "star" any concept in the datagraph

n1 → is starred In → my starred collection

e2 → is starred In → my starred collection

...

This way it's is very simple to make new code and data benefit from previous code/data and vice versa.

Also in order to take full advantage  ontologic approach the 4 old software could have been defined this way

**A meeting note taking tool :** Allows to take note attach to to ANY concept

**A picture to event tool :** You can select some picture you own and assign them to ANY concept

**A sketch tool :** Allowing to quickly draw some sketches and save them and assign them to ANY concept

**A travel diary tool :** Allowing to pin location to ANY concept

