# Project 1

## Web Development project - Student Checkpoint Management Tool
## Overview
Out first project for the Web Development team is to overhaul the Student checkpoint lab tool currently in use for students taking the Programming 1 and Web 2 papers in the B.I.T .The clients(Dale and Krissi) wanted the new tool to improve on the functionality the original tool had and add features such as fixing existing functionality of the original tool, giving the lecturer a notification on a mobile device when a student needs a lab checked off,provide a map to show which student is using which machine, dynamic creation of tools/questions, the tool's general functionality to be heavily responsive as in the future the tool will be used by other lecturers in other Polytech departments.The new tools needs to be thoroughly tested as it will be used by lecturers who may not be proficient with computers.  

**Week 1 - project setup**
The first week of the semester was mostly an introduction to the course, a focus on the individual teams and projects they are responsible for.Being that I want to pursue a career in web development I chose to join the web development team as I would develop my skills further and be able to showcase a final product for my portfolio post B.I.T.

**Week 2 - Project brief**
In week 2 of the project i met with the clients Dale Parsons and Krissi Wood to discuss the requirements for the new tool and develop new ideas that could improve functionality(as described in overview).Before handing over the files to the original tool, Dale and I modified some files and verified that some key information was correct for the tools redevelopment.

**Week 3,4,5 - Database redesign**
In week 3 of the project as suggested by Adon, I was tasked with redesigning the database the original tool used.This redesign was necessary because the tool will be re-written in JavaScript using node.js rather than using PHP and different information needed to be stored for different Polytech departments and to accommodate the new functionality.I began to design the new database using components from the old database as they contained similar information needed.At the end of Thursdays session ,I had completed a rough draft of what the database would look like. Weeks 4-5 were dedicated to better designing the database with Adon periodically reviewing my draft and giving ideas and suggestions to improve on,at the end of week 5 we had developed the final version pictured below.
![Database](https://github.com/chasmccammon/Project-1-Web-Development/blob/master/newdatabasedesign.JPG)

**Week 6 - Database implementation **
Now that we have a design of our new database its time to implement it and create a version that I could test with the old tool,This was simple enough as I only needed to modify the tool and create the tables that I needed and drop the tables that I didn't.After creating the correct tables, I needed to link them through using primary/foreign keys and be careful of the order that I create/drop the tables in order to create the dependencies needed.

