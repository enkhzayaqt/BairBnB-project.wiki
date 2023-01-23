# Database schema

### `users`

| column name       | data type| details                   |
|-------------------|----------|---------------------------|
| `id`              | integer  | not null, primary key     |
| `firstName`       | string   | not null                  |
| `lastName`        | string   | not null                  |
| `username`        | string   | not null, unique          |
| `email`           | string   | not null, unique          |
| `hashedPassword ` | string   | not null                  |
| `created_at`      | date     | not null                  |
| `updated_at`      | date     | not null                  |

+ `has_many Spot`
+ `has_many Booking`
+ `has_many Review`

### `spots`

| column name     | data type| details                   |
|-----------------|----------|---------------------------|
| `id`            | integer  | not null, primary key     |
| `ownerId`       | integer  | not null, foreign key     |
| `address`       | string   |                           |
| `city`          | string   |                           |
| `state`         | string   |                           |
| `country`       | string   |                           |
| `name`          | string   |                           |
| `description`   | string   |                           |
| `lat`           | decimal  |                           |
| `lng`           | decimal  |                           |
| `created_at`    | date     | not null                  |
| `updated_at`    | date     | not null                  |


+ `belongs_to User`
+ `ownerId` references `users`
+ `has_many SpotImage`
+ `has_many Review`
+ `has_many Booking`


### `bookings`

| column name   | data type| details               |
|---------------|----------|-----------------------|
| `id`          | integer  | not null, primary key |
| `spotId`      | integer  | not null, foreign key |
| `userId`      | integer  | not null, foreign key |
| `startDate`   | datetime | not null              |
| `endDate`     | datetime | not null              |
| `createdAt`   | datetime | not null              |
| `updatedAt`   | datetime | not null              |

+ `belongs_to User`
+ `userId` references `users`
+ `belongs_to Spot`
+ `spotId` references `spots`

### `reviews`

| column name   | data type| details               |
|---------------|----------|-----------------------|
| `id`          | integer  | not null, primary key |
| `spotId`      | integer  | not null, foreign key |
| `userId`      | integer  | not null, foreign key |
| `review`      | string   |                       |
| `stars`       | integer  | not null              |
| `createdAt`   | datetime | not null              |
| `updatedAt`   | datetime | not null              |

+ `belongs_to user`
+ `userId` references `users`
+ `belongs_to spot`
+ `spotId` references `spots`
