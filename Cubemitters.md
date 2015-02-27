_Cubemitters are the particle systems of Stonehearth. Instead of emitting 2D particles, cubemitters emit...cubes! In this tutorial, we'll be looking specifically at the fire cubemitter. I highly recommend that you download SHED, load up this effect, and play around as you read._

##Let's start!

Open up firepit_effect inside SHED, then click the green arrow to the right of the cubemitter name to open the JSON file. This file might seem quite daunting, but it's quite straightforward if you take it piece by piece.

First, let's take a look at an overview of the file.

```
{
  "name": "fire",       // The name of the cubemitter (currently has no purpose)
  "duration": 20,       // How long (in seconds) this cubemitter lasts
  "material": "...",    // A material (optional) that describes how the particle is rendered
  "particle": {         // Particle information
    "lifetime": {...},  // How long the particle lasts before it is destroyed
    "speed": {...},     // How fast the particle moves
    "color": {...},     // The color of the particle
    "scale": {...},     // How large or small the particle is
    "rotation": {...},  // How the particle is rotated
    "velocity": {...}   // How fast the particle moves in specific directions
  },
  "emission": {         // Information related to where the particles emit from
    "rate": {...},      // How fast particles are created
    "origin": {...},    // The plane or point particles emit from
    "angle": {...}      // The angle particles emit at
  }
}
```

Cubemitters have **three main sets of properties**:

1. Where they are created
2. How they are created
3. How they behave

###Where they are created
###How they are created
###How they behave
