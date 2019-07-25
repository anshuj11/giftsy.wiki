|Users                 |                    |                                 |                      
|----------------------|--------------------|---------------------------------|
| id                   | integer            | not null, unique, primary key   |
| Username             | string             | not null, unique                |
| Email                | string             | formatted in the form of string |
| password_digest      | string             | not null, unique                |
| session_token        | string             | not null, unique                |
| seller_id            | integer            |                                 |
| shop_name            | string             |                                 |
| likes                |  array of integers |                                 |
| orders               | array of integers  |                                 |
| cart                 | array of integers  |                                 |
| address              | string             |                                 |
| default payment info | encrypted          |                                 |
| created_at           | date               |                                 |
| updated_at           | date               |                                 |
| favorite_shops       | array of integers  |                                 |