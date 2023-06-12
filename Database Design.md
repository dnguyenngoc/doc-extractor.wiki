## 1. Database Diagram
![Database Diagram](./images/db_v1.png)

## 2. Table Detail
***2.1 USER*** <br>

| Field        | Type     | Description                                                   | Constraints               | Default        |
|--------------|----------|---------------------------------------------------------------|----------------------------|----------------|
| _id          | ObjectId | The unique identifier for the user                             |                            |                |
| email        | String   | The email address of the user                                  | Unique, NOT NULL          |                |
| hash_password| String   | The hashed password of the user                                | NOT NULL                  |                |
| role_id      | ObjectId | User's role id                                                | NOT NULL                  | ...            |
| status       | String   | The status of the account                                     | NOT NULL, Value: [active, deactive, unverify] | ...            |
| created_on   | Date     | The timestamp when the user account was created               | NOT NULL                  | now()          |
| updated_on   | Date     | The timestamp when the user account was last updated (optional)|                            | NULL           |


***2.2 USER_DETAIL***
| Field        | Type     | Description                                                   | Constraints               | Default        |
|--------------|----------|---------------------------------------------------------------|----------------------------|----------------|
| _id          | ObjectId | The unique identifier for the user detail                             |                            |                |
| user_name    | String   | User's name                                                    |         |              |NULL      |
| phone_number | String   | The phone number of the user                                  |                |NULL             |
| avatar_url   | String   | The url of user's avatar                                      | NOT NULL           | ...            |
| created_on   | Date     | The timestamp when the user detail was created               | NOT NULL                  | now()          |
| updated_on   | Date     | The timestamp when the user detail was last updated (optional)|                            | NULL           |


***2.3 ROLE***
| Field        | Type     | Description                                                   | Constraints               | Default        |
|--------------|----------|---------------------------------------------------------------|----------------------------|----------------|
| _id          | ObjectId | The unique identifier for the role                            |                            |                |
| role_name    | String   | Role's name                                                   |   NOT NULL      |            | 
| role_description | String   | The description of role                                |                |NULL             |

***2.4 PERMISSION***
| Field        | Type     | Description                                                   | Constraints               | Default        |
|--------------|----------|---------------------------------------------------------------|----------------------------|----------------|
| _id          | ObjectId | The unique identifier for the role                            |                            |                |
| role_id      | ObjectId   | Role's id                                                   |   NOT NULL      |            | 
| permission_description | String   | The description of permission                                |                |NULL             |