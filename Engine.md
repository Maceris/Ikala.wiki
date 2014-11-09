#Subsystems

##Node manager
Handles nodes. Nodes are discreet subsystems that interact with each other to make up the server. They can be loaded, unloaded, enabled and disabled all while the game is running. This is similar to how package management works on some Linux systems, or plugins in the popular Bukkit server for the game Minecraft. They each have a name (such as "console" or "event-manager"), which follow these naming rules:
* Named something simple that describes what the node is and does
* All lower case, using 'a'-'z', '0'-'9', and '-'
* '-' is used for separating words instead of space

Two nodes may not have the same name. Each node has a version, and if there is a name collision trying to load a node, and the new node has a higher version, the old node will be unloaded and the new one loaded in its place. Otherwise the new node is not loaded at all.

##Event System
Used for transmitting data between the nodes and for handling in-game events. Classes can register/unregister with the system to be informed of certain events. The events are dispatched from a queue using a thread devoted to the events.

##Logging
Logs information and warnings. It defaults to the system output streams, but also is capable of outputting logging information to a console or files. Logging info has levels of importance, so what is shown in the output is customizable. Logging output is handled similarly to how events are dispatched, which is logs are dispatched from a queue using a thread devoted to that purpose.