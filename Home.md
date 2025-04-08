This project contains multiple sub-projects:

* ### iOS-App
iOS-App is a iPhone-Application written in Swift with XCode.
It serves as control and monitoring panel. It is especially 
developed to be used by people with visual disabilities or blindness.

[More...](https://github.com/tortik92/ssa-project/wiki/app)

* ### Pads
Pads are the heart of this project. They are soft sport pads and are equiped
with a ESP8266-MCU and Microwave-Radar. They can tell, if a player is on the pad
and can signal to player (sound and bright light) to locate it.

[More...](https://github.com/tortik92/ssa-project/wiki/pads)

* ### Parser
Parser is part of the internal software. It is used to read and 
interpret the [GameCode](https://github.com/tortik92/ssa-project/wiki/gamecode). It communicates with pads 
in order to track players and help them.

[More...](https://github.com/tortik92/ssa-project/wiki/parser)

* ### Server
Server serves as a data holder for the app, website and parser.
It contains the information about each game and its Game-Sequential-Code.
It awaits GET-Requests and sends JSON-Information back.

[More...](https://github.com/tortik92/ssa-project/wiki/server)

* ### Website

Website serves as informational panel of the project. It is especially 
developed to be used by people with visual disabilities or blindness.

[More...](https://github.com/tortik92/ssa-project/wiki/website)