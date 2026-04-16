*System Architecture*

The system follows a three-layer architecture for school management system:

- **Presentation Layer** 
- Vite-powered frontend (HTML, CSS, JS) that renders the UI and communicates with the backend via HTTP requests.
- Display the user interface
- Take user input 
- Show data ( student list, attendance records)

- **Application Layer**
- This layer handles the ineterection between frontend and database.
- Process user ineteraction 
- Perform crud operation logic
- Connects frontend with database
 
- **Data Layer** 
- MariaDB is used as the relational database. 
- Stores student, teacher, subject and attendance data
- Maintains relationship between tables
- Ensures data intrigity using primary and foreign keys

**Architecture flow:** `User → Frontend → Application → Logic → Database`

- The user ineteracts with the frontened interface. 
- The frontend processes input and sends it to the application logic, which interacts with the MariaDB database to store and retrieve data.
