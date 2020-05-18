# Database Schema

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
| gamelist           | array          |                           |
| game_genres        | array          |                           |
| platform           | array          |                           |
| pref_gender        | number         |                           |
| pref_distance      | number         |                           |
| pref_age           | string         |                           |
| pref_connections   | string         |                           |
| profile_questions  | array          |                           |
| liked              | array          |                           |
| passed             | array          |                           |
| blocked            | array          |                           |
| date               | date           | required                  |