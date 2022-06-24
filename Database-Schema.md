View on [dbdiagram.io](https://dbdiagram.io/d/62910fc0f040f104c1aeeb50).

![BeaverNote Schema](https://user-images.githubusercontent.com/95717139/175446492-4ea6a11d-eba7-4dad-9d86-d0dd03f0d074.png)

| column name | data type | details  |
|:-----------:|:---------:|:--------:|
| id | integer | not null, primary key |
| username | varchar | not null, unique |
| email | varchar | not null, unique |
| createdAt | timestamp | not null |
| updatedAt | timestamp | not null |
