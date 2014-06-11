# Welcome to the tournafaux wiki!


## Usage

Enter the names of all participants, and if you wish you can add City and Faction for each player. Then, to randomise opponents, click on the Generate round button.
First round will be random, but the algorithm tries to make players face players from other cities/factions.
Second round, and onwards, will try to match people with equivalent results that have not already played a game against each other.

The app prioritises TP, VP diff and then VP total for scoring and matching.

### Byes

If you enter an uneven amount of players, a bye (-) will be automatically generated. Scoring against this bye will be an average of the other games by the player that was matched against the bye.
The first round (when there is no average), the player will get a temporary 0-0 draw.

If you prefer some other bye scoring strategy, I suggest manually adding the bye during setup.

### New tournament

There is currently no support for multiple tournaments, or saving old ones. When you start a new tournament, simply remove all existing players. 

## Limitations

The application uses localStorage, i.e. it stores all the data you enter in your browser. Because of this you cannot move a tournament from one device to another, so be sure to set everything up on the device you will use during the tournament. 

The application can also be viewed offline if it has been visited before, which is practical if your venue does not have wifi or cell coverage.

Localstorage/offline are features in the Html5 specification, and is only supported from IE 8/-, Firefox 3.5, Safari 4, Chrome 4/5, Opera 10.5/10.6, Iphone 2/2.1 and Android 2