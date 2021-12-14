## Users
| column name    | data type    | details               |
|----------------|--------------|-----------------------|
| id             | integer      | primary key, not null |
| username       | varchar(30)  | not null, unique      |
| firstName      | varchar(100) | not null              |
| lastName       | varchar(100) | not null              |
| email          | varchar(256) | not null, unique      |
| hashedPassword | bytea        | not null              |


## Categories 
| column name    | data type    | details               |
|----------------|--------------|-----------------------|
| id             | integer      | primary key, not null |
| category       | varchar(30)  | not null, unique      |


## Projects 
| column name    | data type    | details               |
|----------------|--------------|-----------------------|
| id             | integer      | primary key, not null |
| title          | varchar(256) | not null, unique      |
| categoryId     | integer      | foreign key, not null |
| userId         | integer      | foreign key, not null |
| albumId        | integer      | foreign key, not null |
| tags           | varchar (500)| not null              |
| description    | text         | not null              |
| created_at     | timestamp    | not null              |
| updated_at     | timestamp    | not null              |

* categoryId references Categories table 
* userId references Users table 
* albumId references Albums table 


## Albums 
| column name    | data type    | details               |
|----------------|--------------|-----------------------|
| id             | integer      | primary key, not null |
| userId         | integer      | foreign key, not null |
| projectId      | integer      | foreign key, not null |

* userId references Users table 
* projectId references Projects table 


## Questions
| column name    | data type    | details               |
|----------------|--------------|-----------------------|
| id             | integer      | primary key, not null |
| title          | varchar(256) | not null, unique      |
| content        | text         | not null              |
| projectId      | integer      | foreign key, not null |
| userId         | integer      | foreign key, not null |

* projectId references Projects table 
* userId references Users table 


## Answers 
| column name    | data type    | details               |
|----------------|--------------|-----------------------|
| id             | integer      | primary key, not null |
| title          | varchar(256) | not null, unique      |
| content        | text         | not null              |
| userId         | integer      | foreign key, not null |
| questionId     | integer      | foreign key, not null |

* userId references Users table 
* questionId references Questions table 


## Comments 
| column name    | data type    | details               |
|----------------|--------------|-----------------------|
| id             | integer      | primary key, not null |
| title          | varchar(256) | not null, unique      |
| content        | text         | not null              |
| projectId      | integer      | foreign key, not null |
| userId         | integer      | foreign key, not null |

* userId references Users table 
* projectId references Projects table 


## Favorites
| column name    | data type    | details               |
|----------------|--------------|-----------------------|
| id             | integer      | primary key, not null |
| userId         | integer      | foreign key, not null |
| projectId      | integer      | foreign key, not null |

* userId references Users table 
* projectId references Projects table 
