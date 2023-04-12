`gitstats` is written in the R6 OOP paradigm.

## Git Platform

Role of this class is to manage different Git Platforms - `GitHub` and `GitLab`.

## Engine

`gitstats` is making use of REST and GraphQL APIs. Methods coordinating (retrieving, formatting_ responses from requests from different APIs are managed by `Engine` classes (basically `RestEngine` and `GraphQLEngine`).

