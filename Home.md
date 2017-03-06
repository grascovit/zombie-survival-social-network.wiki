## Problem description

The world has finally reached its apocalyptic state, where a pandemic caused by a laboratory virus transforms humans and animals into zombies, meat-hungry beings.

You, as a member of the resistance (and last survivor with knowledge in software development) were incubated to develop a system for sharing resources among uninfected humans.

## Features

The system consists of a ***REST API***, which will store information about the survivors as well as the resources that each holds.

For this, the system should have the following functionalities:

- **Register users on the database**:

  A user is defined primarily by their *name*, *age*, *gender* and *last location (latitude, longitude)*.

  When created, a user will contain an inventory of items that the item holds (initially empty).

  Accepted items are: **water**, **food**, **medicine** and **ammunition**.

- **Update user location**:

  A user should be able to update their last location by informing the new latitude / longitude.

- **Mark user as infected**:

  In a chaotic situation like this, it is inevitable that a user of the system will be contaminated.

  In this case, it must be updated on the system as infected.

  An infected user can not exchange, can not manipulate their inventory or be listed in reports (for practical purposes, it is inactive).

  **A user is considered infected when at least 3 other distinguished users of the system reported their contamination**.

  When infected, all items in the user's inventory are **inaccessible**.

- **Add / Remove items from a user's inventory**:

  A user can add / remove items from their inventory.

  The possible items are described in the first option above;

- **Exchange of goods**:

  System users can exchange goods with each other.

  For this, the equivalence table below will be used.
  
  All scales must contain zero final balance, ie the two users must negotiate the same amount of points.

  It is not necessary to register the exchange, just transfer the items between the two users.

| Item | Points |
| ----------- | ---------- |
| 1 Water | 4 points |
| 1 Food | 3 points |
| 1 Medicine | 2 points |
| 1 Ammunition | 1 point |

- **Reports**:

  For consultation purposes, the following reports must be available in the system:

1. Percentage of infected users;
2. Percentage of non-infected users;
3. Average amount of each type of item per user (water / user, food / user, etc);
4. Number of points lost by infected users;

## Technical guidelines:

1. Use the language and framework of your choice;
2. Use a relational database (PostgreSQL, MySQL, etc);
3. REST system, responding to HTTP verbs (POST, GET, UPDATE, etc). The definition of the routes and verbs used is up to you, however try to maintain *standards* and *best practices*;
4. All communication is done via JSON;
5. No authentication required (after all, who will waste time hacking the system with a bunch of zombies out there ?!: P);
6. As the number of survivors is low, traffic in the system will not be high;

## Tips:

1. **Document** your entire system, from how to do *setup* and run tests to created routes, examples of calls to *API* and architectural decisions;
2. **Testing, testing and testing!** In a zombie apocalypse, no one has time to waste doing manual tests, so automate your suite to the fullest;
3. **Use Git**, with small and well-described commits (no single commit with all the code);