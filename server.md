# server

Some Information about Server



## Usage

Domain: https://www.cakelab.co.nl/

* **Get all games:**

* * Method: GET
* * Path: ssa-server  
* * QS: None
* * Content-Type: application/json; charset=utf-8
* * Response-Body:
* * * _Array of Games_
* * * * "name": _Name of the game_
* * * * "description": _Description of the game_
* * * * "version": _Game version_
* * * * "uid": _Universal Id of this game_
* * * * "preferences": _Contains array of preferences_
* * * * * "preference_name": _Preference name_
* * * * * "preference_type": _Preference type_
* * * * * "button_preset": _type of handling this value and buttons_
* * * * * "default_value": _default value of this preference_
* * * * * "min_value": _minimal value_ **Only for preferences type=number**
* * * * * "max_value": _maximal value_ **Only for preferences type=number**
* * * * * "min_length": _minimal text length_ **Only for preferences type=text**
* * * * * "max_length": _maximal text length_ **Only for preferences type=text**
* * * * * "list": _Array of possible values_ **Only for preferences type=list**

* **Get game by uid:**

* * Method: GET
* * Path: ssa-server  
* * QS: uid=<uid>
* * Content-Type: application/json; charset=utf-8
* * Response-Body:
* * * Same as without QS but with one item in array of games