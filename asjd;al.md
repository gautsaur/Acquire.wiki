## **Project Vision**
The purpose of this project is to create a digital version of the board game called "Acquire," where players can place tiles representing hotels on a game board, form hotel chains, buy stock, merge hotel chains, and more. The goal of the game is to be the wealthiest player by the game's end.

The project's **minimum viable product** for the **first iteration** phase will consist of establishing a solid base for the game within Unity. This phase will be utilized for getting familiar with the Unity framework and learning the basics of programming with components and game objects within Unity. The goal for end of the first iteration is to have a basic game board created where tiles can be placed on the board. Basic merging functionality should be present, allowing for visual feedback (i.e. changing tile colors) when tiles are placed adjacent to each other.

The **minimum viable product** for the **second iteration** phase will have the goal of implementing the game's core logic. The game should include a simple board where two to five players can take turns placing tiles. The players should have the ability to create chains by placing two tiles adjacent to each other from a set of 6 randomly given tiles. Once these chains are created players should be able to buy stocks that have a calculated price according to its size from a chain after their turn is overusing their predefined starting balance of $6000. Chains should be able to merge and then players should have the ability to sell, trade, or hold their stocks from the defunct chain. The game will end when one chain has 41 tiles or both chains are safe by having 11 or more tiles in their chain. The majority and minority shareholders' bonuses will be paid out for all active chains and all stocks will be sold. The players can then see who won by determining who has more money. The game should have a restart button to resume testing. A basic UI interface will be added to provide players with essential information about the game and for buying, selling, and trading stocks. Finally, there should be a pregame menu system where players can enter their names or choose to close the game.

## **Process and Tools**
### Software Development Process
The Software Development Process that will be utilized for the duration of the project is Scrum. Our development team is choosing to adhere to the Scrum framework due to its ease of implementation, high adaptability to changing requirements, and ability to maintain a sense of team urgency through the division of work into numerous smaller deadlines. The last quality stands out as being the most important reason for choosing scrum. We want to avoid procrastination and keep a steady workflow throughout the project duration.

### Project Management Tools
As for the team roles, Saurav Gautam will act as the team's product owner, Marcus Goeckner will act as the team's scrum master, and Deepson Khadka will act as the core development team member. Our team is planning on holding meetings twice a week after each class. During these meetings, we will establish each team member's development tasks for the current week's sprint, as well as evaluate current tasks in order to provide each other with feedback. In order to communicate and manage tasks, we will be using Slack and a shared Gantt chart in Excel. We feel that these tools provide us with a simple, efficient, and familiar methodology for scheduling meetings, assigning tasks, and managing deadlines. Gantt charts specifically provide helpful visuals for the progress of tasks and how close approaching deadlines are.

### Language and Framework
With regard to development tools, our team will be utilizing the Unity engine as our game development platform. The main reason for choosing Unity is due to its proven effectiveness in creating beautiful games with relative accessibility for newer developers. Additionally, the ability to access assets through the Unity Asset Store is appealing because we could then focus more time on the core development of the game instead of spending time designing assets. Furthermore, Unity can utilize scripts written in C#, which is the language we will be writing in for the project. Our team prefers C# over other languages for this project due to its simple nature, the ability to write type-safe code, and its diverse set of library functions and data types. We will utilize Unity integration with Visual Studio to write the necessary scripts for the game.

### Version Control
As for the team's distributed version-control system, we will be utilizing GitHub. Marcus Goeckner will act as the gitflow manager, making sure that the master, hotfix, release, develop, and feature branches are all flowing correctly. The two main branches for the project will be the master branch, which should represent a production-ready state of source code, and the develop branch, which should represent the latest delivered development changes. Feature branches that will branch off and merge back into the develop branch. These branches will be removed after they are finished and merged back into develop. Release branches will branch from develop and merge back into develop and master. These branches will indicate new version numbers of the program and adding new features in this branch is prohibited. Hotfix branches will typically branch from master and will merge back into developing and master branches.

## **Requirements Definition**
The following sections define the second development iteration’s requirements.

### (A) User Stories
* As a player, I want to enter my details in the game so that the game can register me as a player and start the game.
* As a player, I want to get tiles randomly each time so that I would have 6 tiles at all times.
* As a player, I want to form and merge hotel chains so that I grow my stock values.
* As a player, I want to buy stocks of available hotel chains so that I can become wealthier.
* As a player, I want to sell my stocks so that I can benefit from the exchanged money by buying newer stocks.
* As a player, I want to know the value of my current stock so that I can use strategies against opponents.
* As a player, I want to check if I won so that the game could end.
* As a player, I want to end or reset the game so that I could exit the current game.

### (B) Task Lists

|Tasks| Projected Time|
|:-------------:| -----:|
| Build a GUI for the start of the game |  2 days|
| Add interface to add the details of the players in the game | 1 day |
| Build a board made of cells for the game | 7 days |
| Build tiles for the game with x and y coordinates    | 1 day |
| Add a turn wise system to the game    | 1 day |
| Add a system to apply game logic each time a player gets its turn    | 7 days |
| Add a system to calculate the stocks and find the winner    |  1 day |
| Add an interface that gives the players options to either reset the game or end the game when the winner is declared    |  1 day |
| ***Total estimated days for the second iteration:*** | ***21 days***|


## **Structural Models**
### Class Diagram
Figure 1.1 is a UML class diagram that represents the diagram represents the overall class structure that will be utilized for the creation of the game. A GameManager class will be used to keep track of all the data in the game, as well as control the game flow. Fields are made public to enable their visibility from within the inspector in Unity.

[[/images/CS 3321 Group Project Class Organization.png]]
                                           
                            Fig: 1.1 (2019). UML Class Diagram[PNG] 


## **Behavioral Models**

### Sequence Diagram
Figure 2.1 is a UML sequential diagram which is based on MVC design pattern. The actor interacts with a UI and creates a player. As a result, the activity controller appears with all set of Player, Tiles and a game board. It is also responsible for the display and interaction of all the events taking place. On the sequence diagram, we have an activation box that indicates the role of the event. There is also a reply message signal which is represented by the solid dotted lines. Moreover, for the if-else condition, we have an alternative box that takes action based on the decision. 

[[/images/Sequence Diagram.png]]

                              Fig: 2.1 (2019). UML Sequential Diagram[PNG]

### State-Machine Diagram
On the other hand, figure 2.2 is a UML behavioral state machine diagram that represents finite state transitions. The black filled circle in figure 2.2 represents the initial state of the system like Players turn in the Acquire game. Similarly, the Solid arrow line represents the transition of the state represented by a rectangle in figure 2.2 which is from placing a tile on the board to building a company in our game. Self transition is the solid arrow representing itself meaning the state is not changing unless the required condition is met. For instance, no company can be built unless an adjacent tile is placed. Eventually, for indicating the end of the game we have filled circle within the circle.

[[/images/UML State machine.png]]

                              Fig: 2.2 (2019). UML State Machine Diagram[PNG]


## **Functional Models**
Figure 3.1 represents an activity diagram for the game. The black filled circle represents the initial point of the system. The directional arrows show the flow of the activity diagram. The rounded rectangular boxes represent an activity and diamond boxes represent the conditional logic in the game. The end of the system is represented by the hollow circle filled with black.

The player will enter its details to the board which is going to decide the turn cycle between players according to the rulebook. The first player will choose 6 tiles and start the game by putting tile on the board. The game logic will check if the tile can form a hotel chain, merge a hotel chain or does nothing shown. The game will follow the logic accordingly. The player will then buy or sell stocks of their hotel chains if possible. The player will then pick a new tile and then the system will check if the game is ended or not by checking through a list of conditional statements. If the game is not ended, the game will go to the next player and that player will go through its turn. If the game is ended, the game will calculate the total amount of money of each player according to the stock chart. The player with the highest money will win the game.

[[/images/Activity Diagram.png]]

                               Fig: 3.1 (2019). UML Activity Diagram[PNG]

## **User Interface**
Figure 4.1 represents a rough outline for the main menu screen UI.

[[/images/AcquireMainMenuUI.png]]

                              Fig: 4.1 (2019). Main Menu UI[PNG] 

Figure 4.2 represents a rough outline for the main gameplay screen UI.

[[/images/AcquireGameplayUI.png]]
 
                              Fig: 4.2 (2019). Game Play UI[PNG] 

Figure 4.3 represents a rough outline for the merge actions popup window UI.

[[/images/AcquireMergeActionUI.png]]

                             Fig: 4.3 (2019). Merge Action UI[PNG] 

## **Lessons Learned**
The hardest part of the project was learning the unique programming paradigm that Unity uses. We went into the project thinking we could write the scripts for the game using the same design concepts that are used for making, for example, a WPF app. However, we quickly learned that understanding the GameObject-Component structure utilized in the Unity framework was going to be essential to creating the game that we wanted. Another issue we encountered was trying to maintain the frequency of meetings that is demanded by the Scrum process. Our team members have a large amount of responsibilities external to the project, which made scheduling our goal of having biweekly meetings a challenge. We overcame this issue by utilizing online communication more often, despite the fact that face-to-face meetings were preferred. We also learned that our overall plan for creating the game needed to be more flexible, as prescribed by the Scrum framework. We started making changes to the structure of the game too late into development, which made further modifications difficult. The lack of knowledge surrounding the Unity framework made planning early on more difficult, and was likely the cause of this issue. Furthermore, we learned that having extensive skills and knowledge in using Git is important for any software project. As the project grew, so did our issues with maintaining proper Git flow. However, due to the issues encountered with Git, we gained valuable experience with git merging, resolving conflicts, task prioritization, and preventing task overlap. Lastly we learned that team communication within a Scrum environment is key. There were periods of time where our team lacked proper communication, and we began working on the project as isolated individuals rather than as a team. This likely resulted from the difficulties in planning meetings and the subsequent decrease in face-to-face interactions. 
