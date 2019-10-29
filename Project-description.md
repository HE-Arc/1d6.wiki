# 1d6
## Introduction
1d6 is a web application which can be used by a group of people to choose an option at random among a given set of options, but where each person can give each option a weight, changing the chances of the outcome.

## Technical description
The backend will use PHP and the Laravel Framework, MySQL for the database and NodeJS for the Websocket server.

## Functionalities
- Authentication
- Groups
    - Owner actions
        - Add / remove poll items
        - Add / remove users
    - User actions
        - Set default weights on poll items
- Start a poll
    - Import default users / items from a group
    - Public / private poll
    - Poll can be shared with a URL
    - Active polls for a user are displayed on the home page
    - Randomly pick an option with respect to the vote results

## Scenario of a group vote
1. Set up the users
    - Optionally select a group to load default users
    - Eventually add / remove users, set the poll public
2. Set up the poll choices
    - Every member of the group can add options
    - The choices can be saved so that the poll can be reused
3. Each user can give weights to the options
    - If the choices are saved, the weights will also be saved
    - It is possible for users to momentarily modify the weights, without changing the saved values
4. Display the total weights given by the users, ranked in descending order
5. Randomly pick an options according to weights (optional)