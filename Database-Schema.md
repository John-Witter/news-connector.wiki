![DB Diagram](https://github.com/John-Witter/news-connector/blob/main/news-connector%20db%20schema%20(1).png)
[DB Diagram Link](https://github.com/John-Witter/news-connector/blob/main/news-connector%20db%20schema%20(2).png)


# **Database Schema**

## **`users`**

| column name    | data type | details               |
| -------------- | --------- | --------------------- |
| id             | int       | not null, primary key |
| username       | varchar   | not null              |
| email          | varchar   | not null, unique      |
| hashedPassword | varchar   | not null              |

## **`tags`**
| column name    | data type | details               |
| -------------- | --------- | --------------------- |
| id             | int       | not null, primary key |
| title          | varchar   | not null, unique      |

## **`interests`**
| column name    | data type | details               |
| -------------- | --------- | --------------------- |
| id             | int       | not null, primary key |
| title          | varchar   | not null, unique      |
| userId         | int       | not null, foreign key |

## **`userTags`**
| column name    | data type | details               |
| -------------- | --------- | --------------------- |
| id             | int       | not null, primary key |
| userId         | int       | not null, foreign key |
| tagId            | int       | not null, foreign key |
- `userId` references `users` table
- `tagId` references `tags` table

## **`saved`**
| column name    | data type | details               |
| -------------- | --------- | --------------------- |
| id             | int       | not null, primary key |
| userId1        | int       | not null, foreign key |
| itemURL        | varchar   | not null              |
- `userId` references `users` table

## **`friends (bonus)`**
| column name    | data type | details               |
| -------------- | --------- | --------------------- |
| id             | int       | not null, primary key |
| userId1        | int       | not null, foreign key |
| userId2        | int       | not null, foreign key |
- `userId1` and `userId2` reference `users` table

## **`shared (bonus)`**
| column name    | data type | details               |
| -------------- | --------- | --------------------- |
| id             | int       | not null, primary key |
| userId1        | int       | not null, foreign key |
| userId2        | int       | not null, foreign key |
| itemURL        | varchar   | not null              |
- `userId1` and `userId2` reference `users` table


