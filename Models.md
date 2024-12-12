This section will try to explain the structure of each model, and the intuition behind the design

* Variable types will be omitted, please check the schema (`*.gql`) files for more detail if some of them are unintuitive for you

# User
The users of this platform. Mainly used for managing the problem creation

## Variables
* `name`: Username
* `email`: Email of the user. Not used for login, but could be useful for verification
* `password`: Hashed password
* `role`: Role, can either be user or admin

## Relations
* `tasks` (hasMany): Every tasks that the user owns 

# Task
Main model to store the data of created tasks. This will be an access point to all important data related to tasks - statement, testcases, etc.

## Variables
* `name`: Short name of the task, used as a reference
* `full_name`: Full name of the task, normally the one shown on the statement
* `time_limit`: Time limit of the task in milliseconds
* `memory_limit`: Memory limit of the task in megabytes

## Relations
* `submissions` (hasMany): Users' submission to the task
* `testcases` (hasMany): Testcases belonging to the task
* `languages` (belongsToMany): Allowed programming languages for the task

# Testcase

# Submission

# Language
