# Registers
Every register is either gettable, settable, or both. This determines which instructions it can be used in
### Ship
    fuel: The current fuel percent of the rocket [gettable]
    velx: The current horizontal velocity of the rocket [gettable]
    vely: The current vertical velocity of the rocket [gettable]
    angv: The current angular velocity of the rocket [gettable]
    alt: The current altitude of the rocket [gettable]
    mass: The current mass of the rocket [gettable]
    rot: The current rotation of the rocket [gettable|settable]
### Engine
    twr: The current thrust to mass ratio of the rocket [gettable]
    ttl: The current throttle of the rocket [gettable|settable]
### World
    grav: The current gravity of the planet/moon [gettable]
    dt: The time that the previous frame took [gettable]
    