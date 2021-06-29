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

## **`friends`**
| column name    | data type | details               |
| -------------- | --------- | --------------------- |
| id             | int       | not null, primary key |
| userId1        | int       | not null, foreign key |
| userId2        | int       | not null, foreign key |

## **`tags`**
| column name    | data type | details               |
| -------------- | --------- | --------------------- |
| id             | int       | not null, primary key |
| title          | varchar   | not null, unique      |

## **`shared`**
| column name    | data type | details               |
| -------------- | --------- | --------------------- |
| id             | int       | not null, primary key |
| userId1        | int       | not null, foreign key |
| userId2        | int       | not null, foreign key |
| itemURL        | varchar   | not null              |

## **`saved`**
| column name    | data type | details               |
| -------------- | --------- | --------------------- |
| id             | int       | not null, primary key |
| userId1        | int       | not null, foreign key |
| itemURL        | varchar   | not null              |

## **`interests`**
| column name    | data type | details               |
| -------------- | --------- | --------------------- |
| id             | int       | not null, primary key |
| userId         | int       | not null, foreign key |
| tag            | int       | not null, foreign key |