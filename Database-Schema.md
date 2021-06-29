![DB Diagram](<iframe width="560" height="315" src='https://dbdiagram.io/embed/60db722edd6a597148254353'> </iframe>)


# **Database Schema**

## **`users`**

| column name    | data type | details               |
| -------------- | --------- | --------------------- |
| id             | int       | not null, primary key |
| username       | varchar   | not null              |
| email          | varchar   | not null, unique      |
| hashedPassword | varchar   | not null              |
| createdAt      | datetime  | not null              |
| updatedAt      | datetime  | not null              |

## **`tags`**
| column name    | data type | details               |
| -------------- | --------- | --------------------- |
| id             | int       | not null, primary key |
| title          | varchar   | not null, unique      |

## **`userTags`**
| column name    | data type | details               |
| -------------- | --------- | --------------------- |
| id             | int       | not null, primary key |
| userId         | int       | not null, foreign key |
| tag            | int       | not null, foreign key |

## **`saved`**
| column name    | data type | details               |
| -------------- | --------- | --------------------- |
| id             | int       | not null, primary key |
| userId1        | int       | not null, foreign key |
| itemURL        | varchar   | not null              |


## **`friends (bonus)`**
| column name    | data type | details               |
| -------------- | --------- | --------------------- |
| id             | int       | not null, primary key |
| userId1        | int       | not null, foreign key |
| userId2        | int       | not null, foreign key |

## **`shared (bonus)`**
| column name    | data type | details               |
| -------------- | --------- | --------------------- |
| id             | int       | not null, primary key |
| userId1        | int       | not null, foreign key |
| userId2        | int       | not null, foreign key |
| itemURL        | varchar   | not null              |
