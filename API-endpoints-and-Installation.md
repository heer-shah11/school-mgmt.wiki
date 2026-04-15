API Endpoints and installation guide for School management system.

*API Endpoints:*

*Student APIs*
- POST/api/student = Add student
- GET/api/students = Get all students
- GET/api/students/:id = Get student by ID
- PUT /api/students/:id = Update student
- DELETE /api/students/:id = Delete student

*Teacher APIs*
- POST /api/teachers = Add teacher
- GET /api/teachers =  Get all teachers
- GET /api/teachers/:id = Get teacher by ID
- PUT /api/teachers/:id = Update teacher
- DELETE /api/teachers/:id = Delete teacher

*Subject APIs*
- POST /api/subjects = Add subject
- GET /api/subjects = Get all subjects
- GET /api/subjects/:id = Get subject by ID
- PUT /api/subjects/:id = Update subject
- DELETE /api/subjects/:id = Delete subject
- PUT /api/subjects/:id/assign-teacher = Assign teacher to subject

*Attendance APIs*
- POST /api/attendance = Mark attendance
- GET /api/attendance = Get all records
- GET /api/attendance/student/:student_id = View by student
- GET /api/attendance/subject/:subject_id = View by subject
- PUT /api/attendance/:id = Update attendance

*Installation Guide:*