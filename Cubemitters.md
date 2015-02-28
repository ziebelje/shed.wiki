_Cubemitters are the particle systems of Stonehearth. Instead of emitting 2D particles, cubemitters emit...cubes! There are a number of different properties you can specify, but once you understand what the different values and types are, cubemitters become fairly easy._

##Let's start!

First, let's take a look at an overview of the file.

```
{
  "name": "...",        // The name of the cubemitter (currently has no purpose)
  "duration": ...,      // How long (in seconds) this cubemitter lasts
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

Each of these properties typically describe two different things:

1. How the particle is created
2. How the particle behaves over it's lifetime (ex: how it moves or scales over time)

Here's a sample of how one of these properties might look.

```
"start": {           // How the particle is created
  "kind": "...",     // CONSTANT, RANDOM_BETWEEN
  "values": ...      // Values that describe this property
},
"over_lifetime": {   // How the particle behaves over it's lifetime
  "kind": "...",     // CURVE, RANDOM_BETWEEN_CURVES
  "values": ...      // Values that describe this property
}

```

Before understanding anything else, it's important to understand the `kind` property.

###CONSTANT
This is simple. If the kind is `CONSTANT`, then the value in the `values` property never changes. In the example below, the scale of every particle will always be `0.1`. This means every particle created will be the same size.
```
"scale": {
  "start": {
    "kind": "CONSTANT",
    "values": [0.1]
  }
}
```

###RANDOM_BETWEEN
The value will be random between the two values you provide. In the example below, the scale of every particle will be randomized between `0.1` and `0.2`, giving you a mix of particle sizes.
```
"scale": {
  "start": {
    "kind": "RANDOM_BETWEEN",
    "values": [0.1, 0.2]
  }
}
```

###CURVE
Curves are used to describe how a property changes over the lifetime of the particle. The values attribute is an array of arrays, where the first value is time (from 0 to 1), and the second value is the actual value. A time value of 0 represents the start of the particle lifespan, and a time value of 1 represents the end.

In this example, the scale of the particle is changing. At time 0, the scale is `0.1`. Halfway into the particle's lifetime, the scale will have doubled to `0.2`. Then the particle will scale down all the way to `0` at the end of it's life before being destroyed.
```
"scale": {
  "over_lifetime": {
    "kind": "CURVE",
    "values": [
      [0.0, 0.1], [0.50, 0.2], [1.0, 0]
    ]
  }
}
```

###RANDOM_BETWEEN_CURVES
This is the most complex of all the options. Instead of following one set curve, each particle will follow a semi-random curve. The properties here define the boundary curves.

In this example, we are defining two curves. One from a scale of `0.1` to `0.2`, and another from `0.1` to `0.5`. This means that all particles will be at a scale of `0.1` at time 0, then scale randomly up somewhere between `0.2` and `0.5` over their lifetime. These curves can have as many points as desired to create a number of complex looks.
```
"scale": {
  "over_lifetime": {
    "kind": "RANDOM_BETWEEN_CURVES",
    "values": [
      [[0.0, 0.1], [1.0, 0.2]],
      [[0.0, 0.1], [1.0, 0.5]]
    ]
  }
}
```

###Particle
This describes information about the particle in two different categories: It's initial behavior (start) and the behavior over it's lifetime (over_lifetime).

####Lifetime
The lifetime of the particles, in seconds.

####Speed
How fast the particles move. By default, all speed is applied in the direction of the emitter. Emitters by default point in the positive z direction. You can change the direction of the emitter by changing the `rx`, `ry`, and `rz` transform values on the effect.

Speed is defined in voxels/second, where the size of a voxel is the size of one terrain voxel. The `over_lifetime` values are scalar values. For example, when defining speed `over_lifetime` to be `2`, you are setting the speed to be 2 times what it originally was, not 2 voxels/second.

####Color
Red, green, blue, and alpha (opacity) components of the particle color. A `CONSTANT` color is defined as the `[r, g, b, a]` components. A `RANDOM_BETWEEN` value is defined as `[[r1, g1, b1, a1], [r2, g2, b2, a2]]`. Each component value will be chosen between the two values you specify. For example, the red value will be chosen between `r1` and `r2`. All values should be between 0 and 1.

When specifying changes over lifetime, use `over_lifetime_r`, `over_lifetime_g`, `over_lifetime_b`, `over_lifetime_a`.

####Scale
This defines the size of the particle. A scale of 1 is the same size as one terrain voxel. When defining scale `over_lifetime`, the values are relative. For example, a scale of `2` in the `over_lifetime` field will double the size of the particle instead of setting it to an absolute scale of 2.

####Rotation
Individual particle rotation in degrees. When specifying over_lifetime values to rotation, use `rotation_x`, `rotation_y`, and `rotation_z` to specify which axis to rotate about.

####Velocity
Velocity describes how the particles move in specific directions. The `start` property is not used here, since a start velocity of the defined speed in the positive z direction is implied.

You should specify `over_lifetime_x`, `over_lifetime_y`, and `over_lifetime_z` here to make particles move in anything other than a straight line.

Important note: The velocity you specify is always relative to the global Stonehearth axis. For example, setting the y velocity to be positive will always move the particle on the global y-axis. Rotating the cubemitter inside of an effect will not change the velocity components.

###Emission
These properties define where and how particles are emitted.

####Rate
Rate in particles/second to create. All cubemitters are capped to 100 particles at any given time and will stop creating new particles once this limit is reached. Effects with multiple cubemitters may have more than 100 particles. Setting this value really high will tend to create a burst of particles.

####Origin
The origin `surface` can be either `RECTANGLE` or `POINT`. If you specify `RECTANGLE`, a rectangle will be created on the xy-axis with the specified width and height. A `POINT` surface will be a single point origin and ignores the values parameter.

####Angle
Emission angle in degrees. It's easiest to understand this using a `POINT` origin. An angle of `0` will emit particles from the origin in a straight line. An angle of `45` will emit particles in a cone that is 45° in every direction from the axis. An emission angle of `90` would create a dome, and an emission angle of `180` would create a sphere.