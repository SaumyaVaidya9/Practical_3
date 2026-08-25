Database college_2 is created.
It is used while creating tables Department, Student_2, Course, Enrollment.
Attributes in table Department are dept_id, dept_Name.
Attributes in table Student_2 are roll_no, name, email, aadhar_no, dept_id where foreign key dept_id references dept_id of table Department.
Attributes in table Course are course_id, course_name, dept_id where foreign key dept_id references dept_id of table Department.
Attributes in table Enrollment are roll_no, course_id, semester, grade where foreign key roll_no references roll_no of table Student_2 foreign key course_id references course_id of table course.
Values are inserted into all four tables and tables are displayed.
Database is normalized upto 3NF.
1NF,2NF and 3NF are satisfied by maintaining single value in each cell, and partial and transitive dependencies are eliminated by separating tables correctly.
