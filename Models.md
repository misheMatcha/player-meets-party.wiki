# Database Model

## `Users`
| column name        | data type      | details                   |
| :----------------- | :------------- | :------------------------ |
| id                 | object_id      | primary key               |
| name               | string         | required                  |
| email              | string         | required                  |
| password           | string         | required                  |
| birthday           | string         | required                  |
| state              | string         | required                  |
| zip                | number         | required                  |
| gender             | string         |                           |
| orientation        | string         |                           |
| relationship       | string         |                           |
| pronouns           | string         |                           |
| height             | string         |                           |
| body_type          | string         |                           |
| ethnicity          | string         |                           |
| languages          | array          |                           |
| politics           | string         |                           |
| education          | string         |                           |
| occupation         | string         |                           |
| religion           | array          |                           |
| sign               | string         |                           |
| tobacco            | string         |                           |
| drinks             | string         |                           |
| marijuana          | string         |                           |
| kids               | array          |                           |
| pets               | array          |                           |
| profile_questions  | array          |                           |
| date               | date           | required                  |