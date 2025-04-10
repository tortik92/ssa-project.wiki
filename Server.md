## Idea

Server serves as a dataholder for the app, website and parser. It contains the 
information about each game and its Game-Sequential-Code. It awaits GET-Requests 
and sends JSON-Information back.

First core idea of the server is a possibility of version control and addition of new games
to the project. You do not need to reprogramm MCUs to get new games on your device or
edit bugs. As long as you have internet, you are always up-to-date.

Second core idea is a possbility of adding and changing new games without need to program.
You just need to create a Game-Sequential-Code and upload it to the server. It is possible
to use own server instead of this one.

***

## Logic

Server consists of two parts:
* Game Description and Information:
This Data is valuable for Control Panels like IPhone-App and Website as they need 
to provide information about available games and possible preferences for this game 
to start. 

* Game-Sequential-Code holder:
Games are uploaded to the server and a retrieved from it. You do not need to store
them locally, which is memory-efficent.

***

## Usage

Domain: https://www.cakelab.co.nl/

### **Get all games:**

* Method: GET
* Path: ssa-server  
* QS: None
* Content-Type: application/json; charset=utf-8
* Response-Body:
  * _Array of Games_
    * "name": _Name of the game_
    * "description": _Description of the game_
    * "version": _Game version_
    * "uid": _Universal Id of this game_

### **Get game by uid:**

* Method: GET
* Path: ssa-server  
* QS: uid= _uid_
* Content-Type: application/json; charset=utf-8
* Response-Body:
  * Same as without QS but only one element and additional parameter of "preferences" with structure:
    * "preferences": _Contains array of preferences_
      * "preference_name": _Preference name_
      * "preference_type": _Preference type_
      * "button_preset": _type of handling this value and buttons_
      * "default_value": _default value of this preference_
      * "min_value": _minimal value_ **Only for preferences type=number**
      * "max_value": _maximal value_ **Only for preferences type=number**
      * "min_length": _minimal text length_ **Only for preferences type=text**
      * "max_length": _maximal text length_ **Only for preferences type=text**
      * "list": _Array of possible values_ **Only for preferences type=list**

### **Get gamecode by uid:**

* Method: GET
* Path: ssa-server/gamecode.php  
* QS: uid= _uid_
* Content-Type: test/html; charset=utf-8
* Response-Body:
  * Gamecode as text