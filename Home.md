This project contains multiple subprojects:

* ### app
App is a IPhone-Appllication written in Swift with XCode.
It serves as control and monitoring panel. It is especially 
developed to be used by people with visual disabilities or blindness.

[More...](https://github.com/tortik92/ssa-project/wiki/app)

* ### pads
Pads are the heart of this project. They are soft sport pads and are equiped
with a ESP8266-MCU and Microwave-Radar. They can tell, if a player is on the pad
and can signal to player (sound and bright light) to locate it.

[[Expand]](https://github.com/tortik92/ssa-project/wiki/pads)

* ### parser
Parser is part of the internal software. It is used to read and 
interprent the Game-Sequential-Code. It communicates with pads 
in order to track players and help them.

[[Expand]](https://github.com/tortik92/ssa-project/wiki/parser)

* ### server
Server serves as a dataholder for the app, website and parser.
It contains the information about each game and its Game-Sequential-Code.
It awaits GET-Requests and sends JSON-Information back.

[[Expand]](https://github.com/tortik92/ssa-project/wiki/server)

* ### website

Website serves as control and monitoring panel. It is especially 
developed to be used by people with visual disabilities or blindness.

[[Expand]](https://github.com/tortik92/ssa-project/wiki/website)