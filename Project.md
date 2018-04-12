# Problem Statement
Nowadays, Establishing student management system via the Internet is more and more popular. This Project is a Web Service Development related to Course Registration and Grade Check. The project provide course registration and grade checking functions for users. For each course, related page will show detailed information and reviews which can help users determine which course is a better choice. Also, the page provide in-course student the function to check the scores. The user is available to search course based on course name, responsible professor, section or department. Once the user find a course in our search engine, the information including description, responsible professor, reviews and other information will be visible. Every user is able to view the comments on each school. The comments are reviewed by in-course or once in-course students. The user with specific roles will be able to see or give the scores for the course. Users can communicate by messages or images.
# Solutions
There are six user roles in my system: student, professor, TA, advisor, admin and anonymous.
There are four domain objects in my system: department, course, section and review.
### User Goals
As a student, he can sign in or register as a student account. He can evaluate and score for the professor, TAs and advisors. Also,He can send messages to advisors to communicate. Meanwhile, he can insert/update/delete/select his own courses registration and see grades in his course list. 
As a professor, he can sign in or register as a professor account. He can insert/update/delete/select students' grade in his domain and do the same thing to courses that he teaches. He has rights to decide which student will be his TA. And also, professor could send messages to advisors to communicate. 
As a TA, he can sign in or register as a TA account. He can insert/update/delete/select students' grades in his domain course. And he can score for the teachers and send messages to advisors.
As a advisor, he can sign in or register as a advisor account. What he will do is to interact with several roles and make things easy to do. Meanwhile, he can add student in a specific section in a course.
As a admin, he can update/delete/insert/view all roles' account and do the same thing to every tables and relations.
As a anonymous, he can check the professor information and related information about classes and courses without sign in or register for any account.
### User to user
Students send messages to advisors, score for professors, TAs and advisors. Professors grade for students in specific section and send messages to advisors. TAs score for the professors and grade for the students. Advisors add students in specific class and send messages to students TAs and professors.
### User to domain object
Students check his department and check/update/delete/insert his course registration. He can also send messages.
Professors send messages, update information about specific section and course.
TAs send messages and give grades in specific course.
Advisors send messages and add someone into course.
### Domain object to domain object
Department contains courses. Course contains sections. Messages interact with other domain objects. 



