# CS-255-Program
CS 255: System Analysis and Design – DriverPass Project

This repository contains my work from CS 255 at Southern New Hampshire University:

CS 255 Project One - DriverPass Business Requirements Document (Project One)
DriverPass System Design Document (Project Two)
Project Summary

Briefly summarize the DriverPass project. Who was the client? What type of system did they want you to design?

The client was DriverPass, a company owned by Liam that wanted to help students pass their driving tests. DriverPass noticed that many students fail the DMV exam because they only study past tests and don't get enough real practice. They wanted a system that gives students online classes and practice tests, plus the ability to book two-hour, on-the-road lessons with a driver. The system needed to let customers and the secretary register students and schedule, change, or cancel lessons; let the owner download reports and see who made each change; let the IT officer manage accounts and passwords; and stay up to date with rule and policy changes from the DMV. It also needed to be cloud-based so DriverPass would not have to manage its own servers or backups.

Reflection

What did you do particularly well?

I think I did a good job turning the interview transcript into clear, specific requirements. I went back to the transcript several times to make sure details like the three packages, the two-hour lessons, the 10 cars and drivers, and the activity log were all captured. In Project Two, I was also proud of my UML diagrams. My activity and sequence diagrams don't just show the "happy path"; they also show what happens when something goes wrong, such as an invalid login, a time slot that is no longer available, or a declined payment.

If you could choose one part of your work on these documents to revise, what would you pick? How would you improve it?

I would revise my use case diagram. It includes six actors and 23 use cases, so some of the lines cross and it can be hard to follow. I would reorganize it by grouping each actor's use cases closer to them and possibly use actor generalization (for example, a general "Employee" actor) so shared use cases like Log In need fewer lines. I would also clean up small details in my activity diagrams, like making sure every end node uses the correct bullseye symbol.

How did you interpret the user's needs and implement them into your system design? Why is it so important to consider the user's needs when designing?

I interpreted the user's needs by carefully reading what each person in the interview asked for and turning each request into a specific requirement and design element. For example, Liam wanted to know who made, modified, or canceled each reservation, so I added an ActivityLog class and logging steps to my diagrams. Liam also wanted to disable packages without needing a developer, so the Package class includes an isActive attribute. Ian did not want to handle backups and security, so I designed the system to be hosted in the cloud with role-based access, encrypted connections, and automatic password resets. Considering the user's needs is important because a system that doesn't solve the client's real problems won't be used, no matter how well it is built. Catching misunderstandings early during analysis is also much cheaper than fixing them after the system has been coded.

How do you approach designing software? What techniques or strategies would you use in the future to analyze and design a system?

I approach designing software by first understanding the problem before thinking about the solution. I start by collecting requirements from the client through interviews and documents, then separate them into functional and nonfunctional requirements. Next, I model the system with UML diagrams: use case diagrams to show who uses the system and what they need to do, activity diagrams to map out each workflow and its decision points, sequence diagrams to show how the parts of the system interact, and class diagrams to define the data and structure. I also use a Gantt chart to plan the schedule and dependencies. In the future, I would keep using these techniques, along with creating early prototypes of the interface, checking in with the client regularly to confirm the design is on track, and writing clear documentation so other developers on my team can understand and build from my designs.
