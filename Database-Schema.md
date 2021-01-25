# Database Schema
A database schema for PostgresQL using Sequelize ORM
### Users
|**Column name**|**data type**|**details**               |
|---------------|-------------|--------------------------|
|`id`           | integer     |not null, primary key     |
|`userName`     |string       |not null, unique          |
|`email`        |string       |not null, unique          |
|`hashPass`     |string       |not null, unique          |

### Photographer
|**Column name**|**data type**|**details**               |
|---------------|-------------|--------------------------|
|`id`           | integer     |not null, primary key     |
|`name`         |string       |not null                  |
|`address1`     |string       |not null                  |
|`address2`     |string       |null                      |                          
|`photoType`    |string       |not null                  |   
|`gallery`      |array        |not null                  |  

### Reviews
|**Column name**|**data type**|**details**               |
|---------------|-------------|--------------------------|
|`id`           | integer     |not null, primary key     |
|`userId`       |integer      |references(User.id)       |
|`photoId`      |integer      |references(Photographer.id)|
|`revContent`   |text         |not null                  |
|`rating`       |integer      |not null                  |

### Booking
|**Column name**|**data type**|**details**               |
|---------------|-------------|--------------------------|
|`id`           | integer     |not null, primary key     |
|`userId`       |integer      |references(User.id)       |
|`photoId`      |integer      |references(Photographer.id)|
|`price`        |decimal      |not null                  |
|`bookingDate`  |dateTime     |not null                  |
|`timeOfShoot`  |string       |not null                  |

### Image
|**Column name**|**data type**|**details**               |
|---------------|-------------|--------------------------|
|`id`           | integer     |not null, primary key     |
|`imageUrl`     |string       |not null.                 |
|`photoId`      |integer      |not null.                 |


