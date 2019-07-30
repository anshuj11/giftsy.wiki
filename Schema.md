|Users                 |                    |                                 |                      
|----------------------|--------------------|---------------------------------|
| id                   | integer            | not null, unique, primary key   |
| Username             | string             | not null, unique                | 
| Email                | string             | formatted in the form of string |
| password_digest      | string             | not null, unique                |
| session_token        | string             | not null, unique                |
| seller_id            | integer            |                                 |
| cart_id              | integer            |                                 |
| address              | string             |                                 |
| default payment info | encrypted          |                                 |
| created_at           | date               |                                 |
| updated_at           | date               |                                 |
| favorite_shops       | array of integers  |                                 |

### Listings
| column_name | type             | constraints                        |
|-------------|------------------|------------------------------------|
| listing_id  | integer          | null: false                        |
| title       | string           | null: false, max 140 characters    |
| category    | string           | choose from allowed categories     |
| subcategory | string           | choose from allowed sub-categories |
| img1        | image            | null: false                        |
| img2        | image            |                                    |
| img3        | image            |                                    |
| img4        | image            |                                    |
| img5        | image            |                                    |
| description | text             | null: false                        |
| tags        | array of strings |                                    |
| color       | string           |                                    |
| price       | float            | null: false, can't be 0            |
| shipping    | float            | null: false                        |
|             |                  |                                    |
|             |                  |                                    |


### Listing Tags


| column_name | type    | constraints                     |
|-------------|---------|---------------------------------|
| tag_id      | integer | null: false                     |
| tag_title   | string  | null: false, max 140 characters |



### Tags and Listing Join Table


| column_name | type    | constraints |
|-------------|---------|-------------|
| Listing_id  | integer | null: false |
| Tag_id      | integer | null: false |


### Shop

| Column_name      | Type    | Constraints                |
|------------------|---------|----------------------------|
| Shop_id          | integer | null false, unique, index  |
| shop_name        | string  | null false, unique         |
| location         | string  |                            |
| description      | string  | null false                 |
| banner           | image   |                            |
| vacation mode    | on/off  | off: By default            |
| sales            | integer | null false(auto populated) |
| seller(username) | string  | null false, unique         |

### Shop and Listings Join Table

| Column_name | Type    | Constraints |
|-------------|---------|-------------|
| Id          | integer | null: false |
| listing_id  | integer | null: false |
| shop_id     | integer | null: false |

### Reviews

| column_name             | data_type | constraints                  |
|-------------------------|-----------|------------------------------|
| Review_id               | integer   | null: false                  |
| Body                    | text      | null: false, minimum 5 words |
| Reviewer_id(user_id)    | integer   | null: false, foreign_key     |
| created_at              | date      | null: false                  |
| stars                   | integer   | null: false 1-5              |

### Reviews Shop Join

| Column_name | data_type | constraints |
|-------------|-----------|-------------|
| id          | integer   | null: false |
| review_id   | integer   | null: false |
| shop_id     | integer   | null: false |

### Likes Listings Users Join

| Column_name      | data_type | constraints |
|------------------|-----------|-------------|
| id               | integer   | not_null    |
| listing_id       | integer   | not_null    |
| liker_id(userid) | integer   | not_null    |

### Order Buyer Join Table

| Column_name | data_type | constraints         |
|-------------|-----------|---------------------|
| id          | integer   | not_null, unique    |
| order_id    | integer   | not_null            |
| user_id     | integer   | not_null            |
| order_date  | integer   | not_null            |


### Cart Listing Join Table

| Column_name | data_type | constraints      |
|-------------|-----------|------------------|
| id          | integer   | not_null, unique |
| cart_id     | integer   | not_null         |
| listing_id  | integer   | not_null         |
| created_at  | datetime  | not_null         |

### Tags Listing Join Table

| Column_name | data_type | constraints      |
|-------------|-----------|------------------|
| id          | integer   | not_null, unique |
| tag         | string    | not_null         |
| listing_id  | integer   | not_null         |

