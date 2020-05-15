Due to our overwhelming love of the game, we have always been curious about tracking and analyzing the outcomes of our favourite drinking *sport*.  This page outlines the data collection capabilities of this project and describes the subsequent performance statistics which are produced.

# What is Snappa?

Great question! You would be wholeheartedly forgiven for being completely ignorant of this game's existence.  We were introduced Snappa over the Summer of 2015 by a good friend, and we immediately saw the potential for endless hours of enjoyment. At its core, Snappa is a team game (read: sport) played with dice and pint glasses at a relatively large table. Each team scores points by throwing their die high in the sky, landing it on the opponents' side of the table and ideally landing in one of the opponents' glasses. There is **a lot** more to it than that, but that is the basic idea.

![Note: these players do not resemble the authors of Snappa Scoreboard, well maybe the guy in the blue...](https://cdn.shopify.com/s/files/1/1453/7090/files/Dye_22_1944x.JPG?v=1560292435)

The abundance of Summer evenings combined with our passion for game design and lead to the cultivation of an entirely different game which is essentially a variant of *"Beer Die"*. The most prominent distinguishing feature between Snappa and Beer Die is whether the players are sitting vs. standing (Snappa is sitting, Beer Die is standing). Why do we still call it Snappa then? Well it's just got a nice ring to it, that's all.

# Basic Measures

The Snappa Scoreboard is inherently a score-tracking application.  We are hoping in future iterations to track defensive performance, but for now we are confined to point-scoring events. These events are tracked in the `scores` table of our database.

Point-scoring events come in two varieties in our dialect of Snappa:

- Throws
- Paddles

## Throws

Players throw their die each round and, provided their throw was high enough **and** lands on the opponents' side of the table, they score in a number of scenarios:

1. The die bounces off the table and is not caught by an opponent.
2. The die **clinks** off an opponent's glass on the table.
3. The die **sinks** an opponent's glass.

Given these possible outcomes, we have a number of measures of player performance at the level of individual games and *career* total:

- `Total Points`: A simple point summation
- `Points per Round`: Number of points scored, divided by the total number of throws
- `Toss Efficiency`: A count of scoring throws, divided by the total number of throws

## Paddles

Paddles, put simply, are a joke which we took too far because it produced some of the most exciting moments of the game. A paddle occurs when the defending team returns a successful throw by *"paddling"* the die with their hand.  In order to be a successful paddle, the die must land on their opponents' side. Of course, a successful paddle could also be paddled back by the Offensive team. Here you can see the recursive possibilities.

> "You miss 100% of the shots you don’t paddle." — Peter the Paddler

If I've lost you at this point, that's totally fine. The main thing to know is that paddles score points in much the same way as throws do, they just look cooler.  As a result, we have a few more fields in order to differentiate the scoring method.

- `Paddle Points`: A simple summation of paddle points
- `Offensive Points per Round`: Number of points scored with successful throws, divided by the total number of throwing rounds
- `Defensive Points per Round`: Number of points scored with successful paddles, divided by the total number of rounds

# ...what did I just read?

This page is incomplete.  It is trying to condense a lot of information that should probably be split over multiple wiki pages, but it should hopefully have accomplished the following:

- Given you some information on what Snappa actually is
- Defined (although simply) the purpose, and methods of the Snappa Scoreboard
- Defined the baseline player performance measures which are being employed

More to come...