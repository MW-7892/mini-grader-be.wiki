This section will try to explain the structure of each model, and the intuition behind the design

* Variable types will be omitted, please check the schema (`*.gql`) files for more detail if some of them are unintuitive for you

# Common Information
This section is for something not specific to any model, but about the entire structure of how the model works

## Centralization
All models is called from gqlgen layer. How it can communicate with GORM is through the directive `@gorm(format: "<gorm tag>")`. Please don't make a separate model in GORM/model layer

## Directives
I will try to explain every directive I made here
* `@authorized`: This query/mutation is only allowed for authorized user
* `@gorm(format: string)`: Add gorm tag into the model. This will be used for migration

## Scope
If you want to scope something, just do it manually in the GORM layer

# User
The users of this platform. Mainly used for managing the problem creation

## Variables
* `name`: Username
* `email`: Email of the user. Not used for login, but could be useful for verification
* `password`: Hashed password
* `role`: Role, can either be user or admin

## Relations
* `tasks` (many2many): Every tasks that the user owns 

# Task
Main model to store the data of created tasks. This will be an access point to all important data related to tasks - statement, testcases, etc.

## Variables
* `name`: Short name of the task, used as a reference
* `full_name`: Full name of the task, normally the one shown on the statement
* `time_limit`: Time limit of the task in milliseconds
* `statement`: Task statement in Markdown format
* `memory_limit`: Memory limit of the task in megabytes
* `is_public`: Whether the task can be accessed just by URL or not

## Relations
* `users` (many2many): User, and the permission to either edit, or view the task. The permission belongs to the `TaskUser` model
* `submissions` (hasmany): Users' submission to the task
* `testcases` (hasmany): Testcases belonging to the task
* `languages` (many2many): Allowed programming languages for the task

# UserTask
Joint table for User and Task. I put this as a special case due to the extra permission field

## Variables
* `permission`: Problem permission of that task belonging to user. Refer to the tasks model on how this is used for query

## Relations
* `user_id` (many2many): User of the joint table
* `task_id` (many2many): Task of the joint table

# Testcase

# Submission

# Language
