# Iteration 2 Domain Model
![domain model new](https://github.com/user-attachments/assets/c3e946ce-99e9-4f79-b5d4-2a4babff9fc8)
There are 2 classes
1. Question class - Represents the poll question.
2. Choice class - Represents the questions in the polls.

The Question class can have multiple Choice classes but a Choice can only be in one question.

# Iteration 3 Domain Model
![image](https://github.com/user-attachments/assets/f6744345-d0ee-4cb2-8c1e-a9bc69018034)

The User is the voter of any Choice. A Choice can have several Users voting on it. The User is also a participant in each Question when they vote for each Choice, therefore, a Question can contain multiple Users.
