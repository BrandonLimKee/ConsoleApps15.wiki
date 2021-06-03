# App04: Social Network - Inheritance
## Description
This application is the first version of a system that will allow users to post messages and photos that other users can view and like. (Any similarities to Facebook is purely coincidental!).  This App is based on the BlueJ book chapter 8 in version 5, there is no video of that chapter.  In BlueJ version 6 it is discussed in chapters 10 and 11.  

[There is a video to guide you through the code refactoring.](https://youtu.be/5zQTaEsYHoE)     
Please read the BlueJ book for a deeper understanding of the concepts covered.
## Web Only Version
If you wish to create a Web version of this app using ASP.NET Core then YOU MUST WATCH      
[Video: Implement App04 with Inheritance and ASP.NET MVC with EF Core](https://youtu.be/FfzFPZVCY8E) and  a second video in Week 8 Pre-Lesson Videos.

You can if you wish create a web only version (NO CONSOLE APP) which would also count as your extension of the requirements worth around 15% of the marks.  The **Post**, **PhotoPost** and  **MessagePost** classes would form the **Model**, the **Controllers** and **Views** would form the NetworkApp and the **NewsPost** classes. 

You must add any images to an **images** folder (the hmtl naming convention folder names start with lower case letters) inside of the wwwroot folder.  There is no need to add code for users to upload image files.  Although that is an extension that would be needed for a full featured application.
## Features
The user can:-
1. Add a message Post to the list of posts.
2. Add a photo or image Post to the list of posts.
3. Display all the posts with their comments and likes
4. Display all the posts for a date/time period (will have to be minutes in the console app)
5. Display all the posts of a particular author
6. Remove a particular post.
7. Add comments to a particular post.
8. Like and unlike a particular post.
## Design
### UML: Use Case Diagram (16 marks)
![caseDiagram](https://github.com/BrandonLimKee/ConsoleApps15/blob/master/ConsoleAppProject/Images/App04CaseDiagram.PNG)
### UML: Class Diagram (14 marks)
![classDiagram](https://github.com/BrandonLimKee/ConsoleApps15/blob/master/ConsoleAppProject/Images/App04ClassDiagram.PNG)
## Testing (18 marks)
Post Message and Photo Test

![Test](https://github.com/BrandonLimKee/ConsoleApps15/blob/master/ConsoleAppProject/Images/App04ConsoleTest1.PNG)

Display all post Test

![Test](https://github.com/BrandonLimKee/ConsoleApps15/blob/master/ConsoleAppProject/Images/App04ConsoleTest2.PNG)

Display all the posts of a particular author Test

![Test](https://github.com/BrandonLimKee/ConsoleApps15/blob/master/ConsoleAppProject/Images/App04ConsoleTest3.PNG)

Remove post Test

![Test](https://github.com/BrandonLimKee/ConsoleApps15/blob/master/ConsoleAppProject/Images/App04ConsoleTest4.PNG)

Comment Test

![Test](https://github.com/BrandonLimKee/ConsoleApps15/blob/master/ConsoleAppProject/Images/App04ConsoleTest5.PNG)

Like Test

![Test](https://github.com/BrandonLimKee/ConsoleApps15/blob/master/ConsoleAppProject/Images/App04ConsoleTest6.PNG)

Unlike Test

![Test](https://github.com/BrandonLimKee/ConsoleApps15/blob/master/ConsoleAppProject/Images/App04ConsoleTest7.PNG)

## Evaluation (20 Marks)
*The student should add five limitations or useful extensions that could be added to the application*
1. Create a desktop version of the app
2. Give the user the choice to like a post while post after post are displayed
3. Let users search for a particular post using ID
4. Allow comments to have authors
5. Add a dislike counter


