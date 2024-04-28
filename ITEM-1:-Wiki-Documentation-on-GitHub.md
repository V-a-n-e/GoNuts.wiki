# ITEM 1.A Team
Group 8:

Vanessa Rodriguez

* For Exercise 3 (Concept Summary, Audience/Customer, Background, Interface Mockups, Design - Use Case Diagram(s), Design - Detailed Design, Application Cost and Projected success, and Schedule)
* Kept track of Weekly meetings (screenshots, updates on Github Projects)
* Created the interfaces for the project
* Created the xml layout and classes(with corresponding test classes) for MainActivity, LoginActivity, CreateAccountActivity, FirestoreAccess, and helped with the Maze and Game. 
* Organized the Wiki Documentation and issues board.

Noor Ashfaq

* For Exercise 3 (Related Work, Frameworks/Services/Cloud/Backends, Testing, and Dependencies)
* Did xml layout and classes(with corresponding test classes)for the Maze, Fox, Squirrel, and Game



# ITEM 1.B: Updated Design Document
https://drive.google.com/file/d/1cjJZ05TYlL0QKH6rUWHYzhoZv0UiDlEH/view?usp=sharing



    Check in one: Fix interfaces(too many), UML diagram, and game logic (make it simpler)
    - less interfaces (Get rid of: select level screen, menu screen, how to play screen, 3 foxes, fox ability to chase, slime abilities, pause screen, you lose screen, victory screen)
    - missing UML class diagram
    - fix Concept Summary (should be edited based on new concept (no longer mentions slime abilities or fox ability to chase))
    - fix Application Cost and Projected Success (explain charge for development or cost to customers)
    - fix Use Case diagrams (should reflect the interfaces, idea behind to game)
    - fix Testing (need to discuss Unit and Integration testing)
    - Schedule (done on Github(not trello))
    - fix Dependencies (add cloud and learning database)

    Check in two: Fix interfaces(make even more eimpler), UML diagram, and add UML classes diagram
    - less interfaces (get rid of start button on home screen and put buttons for login and create account instead, added 3 lives to the squirrel and arrow buttons that control the squirrel, fox should not throw slime diagonally, leaderboard appears at the end of the game(whether player wins or loses))
    - fix UML diagram (should relect new interfaces and game logic)
    - missing UML class diagram (classes for coding)

    Check in three: Fix Github Project and UML classes diagram(needs more functions(ie. for Fox class) and edit names of classes)
    - fix UML class diagram (classes like the fox class need more functions and add Activity at the end of the classes' names)
    - edit Github issues board (add labels, milestones, description, images, assignments, etc.)

    Check in four: Fix class names and get rid of Door class and input that information into Maze
    - fix UML class diagram (classes should have Activity at the end if it involves interface: Leaderboard, Login, and Create Account)

Besides these changes from the earlier stages, there have been new changes throughout the development of the app:
- The maze layout looks different and is randomly generated (3 times total) whether the squirrel loses a life when is hit by the slime or is able to reach the acorn(end of the maze)

# ITEM 1.C: Completion Discussion 

As mentioned above there were some changes from the approved design document including:
- Less classes used
- The fox does not move, the slime is trying to target the squirrel as he navigates to find the acorn
- There is no longer acorns scattered throughout the map for the squirrel to collect
- Buttons are not used to control the squirrel, the game is touch screen so that the player drags the squirrel through the maze
- Squirrel is represented by a brown square
- Slime is represented by an orange circle

(Wanted to mention the application was working fine but when both of our codes combined the app was not running but the Test cases still worked. I restarted the app from scratch and here it is: https://github.com/V-a-n-e-s-s-a/MyApplication)

## Resources

Creating a xml file:

    https://developer.android.com/studio/write/layout-editor#:~:text=Use%20Android%20Studio's%20main%20menu,-In%20the%20Project&text=In%20the%20main%20menu%2C%20select,Finish%20to%20create%20the%20layout.

Using intent to go from one activity to another

    https://www.youtube.com/watch?v=tZvjSl9dswg

Custom Textview

    https://stackoverflow.com/questions/3496269/how-to-put-a-border-around-an-android-textview

Custom EditText:

    https://www.youtube.com/watch?v=C4Ed3igyT7Q
    https://www.youtube.com/watch?v=V0AETAjxqLI
    https://stackoverflow.com/questions/22712197/add-spaces-before-text-you-entered-in-edittext

Recycler and ListView differences:

    https://medium.com/@zelii/differences-between-listview-and-recyclerview-f04c20ad10f7#:~:text=RecyclerView%20and%20ListView%20are%20useful,use%20for%20basic%20list%20layouts.

Examples of Listview

    https://www.youtube.com/watch?v=BT8dKLAOvYM
    https://www.youtube.com/watch?v=aUFdgLSEl0g

Idea for implementing Maze:

    https://www.youtube.com/watch?v=I9lTBTAk5MU

JUnit4 Testing dependency and examples:

    https://stackoverflow.com/questions/28843304/how-to-run-a-simple-junit4-test-in-android-studio-1-1
    https://www.youtube.com/watch?v=zJuFYqnBcgQ&list=PLgCYzUzKIBE_ZuZzgts135GuLQNX5eEPk&index=4


Final Scrum/Kanban board:
![Image](https://github.com/V-a-n-e-s-s-a/GoNuts/assets/90715338/f2517290-b25d-414e-93b2-19f7c11c71ed)

# ITEM 1.D: CODE Design: UML Class Hierarchy Diagram 

- At the start of the Project:
<img width="965" alt="UML" src="https://github.com/V-a-n-e-s-s-a/GoNuts/assets/90715338/edc3850d-b91d-4a4c-805a-36e6b53796f8">

- After the Project:
<img width="751" alt="Screen Shot 2024-04-27 at 5 19 34 AM" src="https://github.com/V-a-n-e-s-s-a/GoNuts/assets/90715338/2079eb3e-af8f-4122-b6ce-fe6bd94b6207">


# ITEM 1.E: JUnit Test Cases

Results of running each JUnit Test Case:
- MainActivityTest :
<img width="946" alt="Maina" src="https://github.com/V-a-n-e-s-s-a/GoNuts/assets/90715338/b2ce36b0-7005-4cfd-ab51-00173a56c167">

- LoginActivityTest :
<img width="959" alt="logina" src="https://github.com/V-a-n-e-s-s-a/GoNuts/assets/90715338/21fc5fe3-356a-4aeb-8171-004844ce339e">


- CreateAccountActivityTest :
<img width="1408" alt="createa" src="https://github.com/V-a-n-e-s-s-a/GoNuts/assets/90715338/95c5f5e3-5347-450d-8b23-949ee64bf646">

- LeaderboardActivityTest :
<img width="1198" alt="leaderboarda" src="https://github.com/V-a-n-e-s-s-a/GoNuts/assets/90715338/4c75c89f-d8bd-4070-ac98-b6ef74b62390">


- FirestoreAccessTest :
<img width="1431" alt="firea" src="https://github.com/V-a-n-e-s-s-a/GoNuts/assets/90715338/8181e56c-2eb5-4cdc-8532-10c4a608db6f">

- MazeTest :
<img width="962" alt="mazea" src="https://github.com/V-a-n-e-s-s-a/GoNuts/assets/90715338/060388d1-0444-4beb-8776-1d136613684d">

- GameTest :
<img width="1418" alt="gamea" src="https://github.com/V-a-n-e-s-s-a/GoNuts/assets/90715338/14327b44-8c37-4fc2-917a-fb61354b77e3">

# ITEM 1.F: Issues Tracking Screen Shots + Presence on GitHub
Beginning of the Project:

<p align="center">
<img src="https://github.com/V-a-n-e-s-s-a/GoNuts/assets/90715338/fb1f4d92-b2e5-447b-ac69-74c10c88eea5" width=700 height=500>
</p>

Middle of the Project:

<p align="center">
<img src="https://github.com/V-a-n-e-s-s-a/GoNuts/assets/90715338/fde3fe5a-7240-4e86-894c-a79742bdbeeb" width=700 height=400>
</p>

End of the Project:

![Image](https://github.com/V-a-n-e-s-s-a/GoNuts/assets/90715338/f2517290-b25d-414e-93b2-19f7c11c71ed)

# ITEM 1.G: System Level Testing:

## ITEM 1.G.1 App Testing 

Main screen:
![Image](https://github.com/V-a-n-e-s-s-a/GoNuts/assets/90715338/1df1273d-e7da-47b5-921a-d0fc3e93c7ab)

Entering email for login/create account:
![Image](https://github.com/V-a-n-e-s-s-a/GoNuts/assets/90715338/5a81aa92-13b1-424c-a186-e632e63337a6)

Entering password for login/create account:
![Image](https://github.com/V-a-n-e-s-s-a/GoNuts/assets/90715338/d4011a89-5e43-4581-851e-2a3c4774f3d6)

Created account:
![Image](https://github.com/V-a-n-e-s-s-a/GoNuts/assets/90715338/b311daae-6f5c-4f43-b40e-3cf5ca8588c9)

Logged in:
![Image](https://github.com/V-a-n-e-s-s-a/GoNuts/assets/90715338/44e611d1-ffc4-4cde-bc56-d92258e2aa81)

Starting to play and move a bit:

<img width="900" alt="Screen Shot 2024-04-27 at 4 36 27 AM" src="https://github.com/V-a-n-e-s-s-a/GoNuts/assets/90715338/50e927e5-e730-4198-91a8-9ac03af6a6ed">

Slime catching up:

<img width="900" alt="Screen Shot 2024-04-27 at 4 50 14 AM" src="https://github.com/V-a-n-e-s-s-a/GoNuts/assets/90715338/bbef626d-a1f4-4bfc-882a-5f00f8f04d72">

Lives going down, score going up:
<img width="900" alt="Screen Shot 2024-04-27 at 7 28 01 AM" src="https://github.com/V-a-n-e-s-s-a/GoNuts/assets/90715338/8a88aadb-0877-41f1-97b9-e257c1ab74ba">


Leaderboard when game is over:

<img width="900" alt="Screen Shot 2024-04-27 at 6 19 13 AM" src="https://github.com/V-a-n-e-s-s-a/GoNuts/assets/90715338/abf9857d-fa37-4656-a986-e4a17af69f42">



## ITEM 1.G.2 Database Testing 
Before results of Authentication:


![Image](https://github.com/V-a-n-e-s-s-a/GoNuts/assets/90715338/9175f857-0dbd-4207-8a69-34e384401f94)

After results of Authentication:

For Create Account:
![Image](https://github.com/V-a-n-e-s-s-a/GoNuts/assets/90715338/f922e2f9-d84c-4c29-ae34-89026d42f74b)

For Login:
![Image](https://github.com/V-a-n-e-s-s-a/GoNuts/assets/90715338/1677a2db-3d6a-4da8-9303-450719b154a2)

For Leaderboard:
![Image](https://github.com/V-a-n-e-s-s-a/GoNuts/assets/90715338/155921c4-3df6-46d5-9d77-9216a87dd2e2)

Before Results for Database:

![Image](https://github.com/V-a-n-e-s-s-a/GoNuts/assets/90715338/99805259-8e62-49f8-9ad5-b46501de4ce4)


After Results for Database:
![Image](https://github.com/V-a-n-e-s-s-a/GoNuts/assets/90715338/6b6a5ac8-b3e5-43f8-ba10-9a7e36d259dd)