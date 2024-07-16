Used [MySQL Workbench](https://dev.mysql.com/doc/workbench/en/)

We've done our connection with the database with [MySQL.Data](https://www.nuget.org/packages/MySql.Data/)

## PlanMe ER diagram
![](https://cdn.discordapp.com/attachments/1129143488173330503/1262718787552284723/image.png?ex=66979e03&is=66964c83&hm=7c723dc57839c9c3e73e66a0ad93ad81c1cc66e881f07d6a5f7b8cc4f5e2b078&)

## Database relationships descriptions
+ ***check_time*** stores last **date**, user has been loged and current phrase **id** for the day.
+ ***phrase*** stores phrases (total of 390 phrases) and has **id** as a primary key.
+ ***users*** stores **username** and **password** for every user and has **id** as a primary key.
+ ***list_of_tasks*** stores name of the list and has **id** as a primary key. 
     Related to table ***users*** via **id** column that references the **user_id** column in that table.
+ ***tasks*** stores status (i.e., whether it **is done** or not) and task **text** for every list. Related to the ***list_of_tasks*** table via **list_id** column that references the **id** column in that table.
+ ***events*** stores event's **name**, **date**, **time** and **info**. It has **name**, **date** and **time** as primary keys. Related to table ***users*** via **id** column that references the **user_id** column in that table.

