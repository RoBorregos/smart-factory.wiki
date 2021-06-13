# Factory Task Manager

## Overview
The process of assigning individual robots to sub-tasks of a given system-level task is called task allocation, and it is a key functionality required in our Multi-Robot System (MRS). To implement this functionality in the system, a module called "Factory Task Manager" was designed and implemented.

Since one objective of the project is to achieve as much flexibility as possible in the number of robots available during production, the algorithm to assign a task must be independent of the mobile robot platform. This means that it should be able to delegate a task T to the robot most suitable for such task without depending on a fixed number of robots to be available to receive it. As a consequence, each robot must be responsible of entering the selection process for the task. 

Another consideration for the chosen algorithm is the small-scale number of mobile agents present in our system, which eliminates some issues that arise in the network when a much higher amount of robots are present. 

## Market-Based Auction

![SystemOverview](https://user-images.githubusercontent.com/14225515/113627114-e2e4ed00-9617-11eb-9082-114a22253d11.png)