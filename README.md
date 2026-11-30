# Project 1 - CS371
Date: 11/30/2026

Contact Info
============

Group Members & Email Addresses:

    Holden Kennedy, holdenleekennedy06@gmail.com
    Chenxiang Jiang, cji233@uky.edu
    Omar Ellala, Otel223@uky.edu

Versioning
==========

Github Link: https://github.com/KennedyHolden/Project-1---CS371

General Info
============
This file describes how to install/run your program and anything else you think the user should know.

To run this project as intended: Have one host run pongServer.py and have at least 2 other hosts run pongClient.py and input
    the hosts IPv4 address. This will work when all hosts are connected to the same local network. The port used by the server
    is "5000" and is a hardcoded value within pongServer.py.

Install Instructions
====================

Run the following line to install the required libraries for this project:

`pip3 install -r requirements.txt`

Known Bugs
==========
The only known bug that we have found while playtesting the application is in regards to guaranteeing ball position and score priority. After a certain series of paddle hits the player who started with a higher sync value if one exists can maintain ball position and score priority for longer than intended. This bug temporarily affects the game as the sync values are reinitialized after a rematch is accepted. 


