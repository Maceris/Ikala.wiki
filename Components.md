Components are a large part of an what makes up an entity. All entities are essentially a generic thing that has various components added to it to make something unique. These are like interfaces that can be added and removed from entities dynamically to modify their behavior and capabilities.

# Types of component
## Effects
Allows the entity to have effects applied to it. (W.I.P.)
## Health
Provides health to an entity. Typically it will be some positive number, and when it reaches zero, the entity is destroyed. This has min/max possible values, default min/max values. It also allows you to get, set, and modify health and min/max health values, as well as toggle immortality for an entity.
## Inventory
Provides slots for an inventory and methods for accessing and manipulating contents. Items may or may not be able to stack above one item, and each inventory slot can only hold one item stack.
## Skills
A list of abilities that an entity has. These act as limitations on what the entity can and cannot do, as well as track how proficient they are at doing any particular thing. (W.I.P.)