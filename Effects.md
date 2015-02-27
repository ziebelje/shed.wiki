#Effects

_Effects in Stonehearth are nothing more than a set of data that describes how something looks, moves, and sounds. All effects are broken up into multiple tracks, each with a distinct type. In this tutorial, we'll be looking specifically at the firepit effect. I highly recommend that you download SHED, load up this effect, and play around as you read._

**Assumptions**

- You understand JSON
- You know how to unpack a mod from the .smod file into a directory
- You understand how files are referenced inside Stonehearth JSON files
- You know how to download and run SHED

##Let's start!

Open up firepit_effect inside SHED, then click the green arrow to the right of the effect name to open the JSON file. You'll see that it's really nothing more than a list of tracks. Each of the tracks will be one of several types.

###Cubemitter tracks
```
"cubemitter": {                                         <-- Unique name for this track
  "type": "cubemitter",                                 <-- Always "cubemitter"
  "cubemitter": "particles/fire/fire.cubemitter.json",  <-- The path to the cubemitter file¹
  "loop": true,                                         <-- Whether or not to loop the cubemitter track
  "transforms": {
    "x":0,          <┓
    "y":0,          <╋-- Translation on the x, y, and z axis
    "z":0,          <┛
    "rx":90,        <┓
    "ry":0,         <╋-- Rotation on the x, y, and z axis
    "rz":0          <┛
  }
}
```
####Try it!
There isn't much to play around with here, but the best way to learn what each transform does is to try changing it and see what happens. Saving changes to a file will automatically update the effect in SHED.

###Sound tracks
[todo]

###Light tracks
[todo]


_Note: You can create as many different tracks as you like, even more than one of the same type! This opens up an infinite amount of possibilities for your effects._

---
[1] You might notice that the cubemitter file points to a file that seemingly does not exist. The Stonehearth effects often point to relative paths that start with something like "particles". Conventional knowledge says there should be a subfolder called "particles" in the same folder as firepit_effect.json. This is not true; for some specific rendering items like cubemitters, these paths are relative to the /stonehearth/data/horde/ directory. Thanks to @RepeatPan for this bit of insight.
