### `users`

| **column name**   | **data type**     |**details**        |
| ------------- |:-------------:|--------------:|
| id            | integer       | not null, primary key     |
| email | string | not null, indexed, unique |
| password_digest | string | not null |
| session_token | string | not null, indexed, unique|
| created_at | datetime | not null| 
| updated_at | datetime | not null|
  * index on email, unique: true
  * index on session_token
Associations:
  * has_one :cart
  * has_one :wishlist
  * has_many :reviews

### `reviews`

| **column name**   | **data type**     |**details**        |
| ------------- |:-------------:|--------------:|
| id            | integer       | not null, primary key     |
| title | string | not null |
| description | string | not null |
| user_id | integer | not null |
| created_at | datetime | not null| 
| updated_at | datetime | not null|
Associations:
  * belongs_to :user

### `cart`

| **column name**   | **data type**     |**details**        |
| ------------- |:-------------:|--------------:|
| id            | integer       | not null, primary key     |
| user_id | integer | not null, indexed, unique|
| created_at | datetime | not null| 
| updated_at | datetime | not null|
  * index on user_id, unique: true
Associations:
  * belongs_to :user
  * has_many :cart_items

### `wishlist`

| **column name**   | **data type**     |**details**        |
| ------------- |:-------------:|--------------:|
| id            | integer       | not null, primary key     |
| user_id | integer | not null, indexed, unique|
| created_at | datetime | not null| 
| updated_at | datetime | not null|
  * index on user_id, unique: true
Associations:
  * belongs_to user
  * has_many :wishlist_items

### `products`

| **column name**   | **data type**     |**details**        |
| ------------- |:-------------:|--------------:|
| id            | integer       | not null, primary key         |
| name    | string        | not null        |
| description     | string        | not null        |
| details | text | not null |
| price     | integer        | not null        |
| category_id | integer | not null |
| created_at | datetime | not null| 
| updated_at | datetime | not null|
Associations:
  * belongs_to :category
  * has_many :cart_items
  * has_many :wishlist_items
  * has_many :reviews

### `categories`

| **column name**   | **data type**     |**details**        |
| ------------- |:-------------:|--------------:|
| id            | integer       | not null, primary key         |
| name    | string        | not null        |
| category_id | integer | not null |
| created_at | datetime | not null| 
| updated_at | datetime | not null|
Associations:
  * has_many :products