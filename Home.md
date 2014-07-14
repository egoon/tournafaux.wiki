# Welcome to the tournafaux wiki!

## Definition

Tournafaux is a tournament planner for [Swiss-style tournaments](http://en.wikipedia.org/wiki/Swiss-system_tournament). It is designed for use in [Malifaux](http://en.wikipedia.org/wiki/Malifaux), but can probably be used in other games and sports as well. Additional tournament styles (round robin, single elimination, double elimination etc) may be added in the future.

## Usage

Enter the names of all participants, and if you wish you can add City and Faction for each player. Then, to randomise opponents, click on the Generate round button.

### First round generation
First round will be random, but the algorithm tries to make players face players from other cities/factions.

### Subsequent round generation
Second round, and onwards, will try to match people with equivalent results that have not already played a game against each other. It will start with the highest ranked player, among those with least options for opposition, and match her against the highest ranking available opponent. And repeats.

### Ranking
The app ranks TP, VP diff and then VP total for scoring and matching. ([A setting for this will be available in the future](https://github.com/egoon/tournafaux/issues/8))

### Table assignment
Players will be assigned to tables they have not played on before, if possible. It is assumed that there are #players/2 tables in the tournament. ([A setting for this will be available in the future](https://github.com/egoon/tournafaux/issues/22))

### Byes
If you have an uneven amount of players, a Bye will be automatically generated. In the first round a random player will be matched against the bye. In the next rounds the player with the lowest score, that has not already received a bye, will get the bye.

#### Average Bye
Scoring against this bye will be an average of the other games by the player that was matched against the bye.
The first round (when there is no average), the player will get a temporary 0-0 draw.

#### Gaining Grounds 2014 Bye
A player that receives the bye will score 3 TP, 10 VP and +5 VP diff.

### Ringer
A Ringer is a good friend or other person who agrees to step in and play, should the number of players be uneven. And concede should the number of players even out again, due to disqualifications or forfeits.

#### Non-Competing Ringer
If a tournaments organiser steps in as Ringer, she will not be part of the final results, and will be matched like a bye.

#### Competing Ringer
A regular Ringer will, assuming she takes part of the entire tournament, be treated and matched like a regular player. 

### Tournament Types

#### Swiss 
A non-elimination tournament played over a number of rounds that may be fewer than the number of participants. Each round each player will face an opponent with similar points, that has not been faced before. See [Wikipedia: Swiss-system tournament](http://en.wikipedia.org/wiki/Swiss-system_tournament) for more details.

#### Gaining Grounds 2014 Swiss-like
Like the Swiss system, but players may face each other more than once, if they have played at least two rounds against other opponents. So a player may face the same person in round 1 and round 4.

### New tournament

There is currently no support for multiple tournaments, or saving old ones. When you start a new tournament, simply remove all existing players. (Some means of saving historic tournaments will probably be available in the future)

## Data storage

The application uses localStorage, i.e. it stores all the data you enter in your browser. Because of this you cannot move a tournament from one device to another, so be sure to set everything up on the device you will use during the tournament. (Some means of copying and sharing tournaments will probably be available in the future)

### Limitations
Localstorage is a feature in the Html5 specification, and is only supported from IE 8, Firefox 3.5, Safari 4, Chrome 4, Opera 10.5, Iphone 2 and Android 2

## Offline viewing

The application can also be viewed offline if it has been visited before, which is practical if your venue does not have wifi or cell coverage. 

### Limitations
Offline viewing is a feature in the Html5 specification, and is only supported from Firefox 3.5, Safari 4, Chrome 5, Opera 10.6, Iphone 2.1 and Android 2, and not available in IE.