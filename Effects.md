_Effects are nothing more than a set of data that describes how something looks, moves, and sounds. All effects are broken up into multiple tracks, each with a distinct type._

##Let's start!

If you oepn up an effect file, you'll see that it's really nothing more than a list of tracks. Each of the tracks will be one of several types.

###Cubemitter tracks ([Read more](https://github.com/ziebelje/shed/wiki/Cubemitters))
```
"cubemitter": {           <-- Unique name for this track
  "type": "cubemitter",   <-- Always "cubemitter"
  "cubemitter": "...",    <-- The path to the cubemitter file¹
  "loop": ...,            <-- Whether or not to loop the cubemitter track
  "transforms": {
    "x": ...,             <┓
    "y": ...,             <╋-- Translation on the x, y, and z axis, in voxels
    "z": ...,             <┛
    "rx": ...,            <┓
    "ry": ...,            <╋-- Rotation on the x, y, and z axis, in degrees
    "rz": ...             <┛
  }
}
```
####Try it!
There isn't much to play around with here, but the best way to learn what each transform does is to try changing it and see what happens.

###Sound tracks
[todo]

###Light tracks
[todo]


_Note: You can create as many different tracks as you like, even more than one of the same type! This opens up an infinite amount of possibilities for your effects._

---
¹ You might notice that the cubemitter file points to a file that seemingly does not exist. The Stonehearth effects often point to relative paths that start with something like "particles". Conventional knowledge says there should be a subfolder called "particles" in the same folder as firepit_effect.json. This is not true; for some specific rendering items like cubemitters, these paths are relative to the /stonehearth/data/horde/ directory. Thanks to @RepeatPan for this bit of insight.
