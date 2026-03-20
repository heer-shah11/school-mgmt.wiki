Welcome to the school-mgmt wiki!


Progress: 

In the last two sessions, we downloaded and installed the necessary applications and tools for creating our project. We first installed IntelliJ IDEA and created our student accounts. Once we had done that, we installed wsl using the terminal (command prompt : wsl --install). The next thing we installed was MariaDB, which is an open-source relational database management system. We also created this repository on github, where we will be uploading the code and progress. Also we set up Node js in our systems, which will allow us to use JavaScript -the language we decided to create our project with- to write command-line scripts and server-side scripting. 

Till now, we have completed the main planning and database design of the School Management System. We created four database tables: Student, Teacher, Subject, and Attendance using MariaDB. Each table is designed with proper attributes, primary keys, and foreign keys to maintain correct relationships between data. The Attendance table is used to connect students and subjects and store attendance status.

We also defined the relationships between tables, such as one teacher teaching multiple subjects and one student having attendance records for different subjects. The database structure is organized to avoid data repetition and maintain consistency.

Along with database design, we planned and listed all functional modules for Student, Teacher, Subject, and Attendance. These modules include adding, updating, deleting, and viewing records. All the work done so far is documented clearly and uploaded to GitHub. This stage completes the database structure and functional planning of our DBMS project.

After finishing the database design, we started working on the development part of our project.

First, we worked on the backend using Node.js. We created the main file (index.js) and connected it with the database using db.js. Then we made APIs to add, update, delete, and view data for Students, Teachers, Subjects, and Attendance. These APIs help the frontend and database to communicate.

After that, we worked on the frontend using Vue.js. We created a frontend folder and designed simple pages where users can manage data easily. The frontend is connected with the backend APIs so that all operations can be done from the user interface.

We also organized our project properly by using different folders like frontend, src, and others. This makes the project clean and easy to understand.

We updated files like README.md and .gitignore and regularly uploaded our work on GitHub.

Now, our backend and frontend are connected and the system is working for basic operations.

Current Status:

1.  Database is ready
2.  Backend is working
3.  Frontend is connected
4.  Project is organized properly



