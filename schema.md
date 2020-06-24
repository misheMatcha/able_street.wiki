# Database Schema

## `Users`
| column name        | data type      | details                   |
| :----------------- | :------------- | :------------------------ |
| id                 | object_id      | primary key               |
| name               | string         | required                  |
| email              | string         | required                  |
| password           | string         | required                  |
| designs            | array          |                           |
| collections        | string         |                           |
| messages           | string         |                           |
| date               | date           | required                  |