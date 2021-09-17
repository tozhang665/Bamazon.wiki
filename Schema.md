## users
| column Name     	| data type 	| details                     	|
|-----------------	|-----------	|-----------------------------	|
| id              	| integer   	| not null, primary key       	|
| email           	| string    	| not null, indexed, unique   	|
| username        	| string    	| not null, indexed, unique     |
| password_digest 	| string    	| not null                    	|
| session_token   	| string    	| not null, indexed,unique    	|
| created_at      	| datetime  	| not null                    	|
| updated_at      	| datetime  	| not null                    	|

* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true


## products

| column Name 	| data type 	| details               	|
|-------------	|-----------	|-----------------------	|
| id          	| integer   	| not null, primary key 	|
| title       	| string    	| not null              	|
| description 	| string    	| not null              	|
| price       	| float     	| not null              	|
| created_at  	| datetime  	| not null              	|
| updated_at  	| datetime  	| not null              	|

## Product Reviews

| column Name 	| data type 	| details                        	|
|-------------	|-----------	|--------------------------------	|
| id          	| integer   	| not null, primary key          	|
| user_id     	| integer   	| not null, indexed, foreign key 	|
| product_id  	| integer   	| not null, indexed, foreign key 	|
| body        	| text      	| not null                       	|
| rating      	| integer   	| not null                       	|
| created_at  	| datetime  	| not null                       	|
| updated_at  	| datetime  	| not null                       	|

* index on user_id
* index on product_id

## Cart

| column Name        	| data type 	| details                        	|
|--------------------	|-----------	|--------------------------------	|
| id                 	| integer   	| not null, primary key          	|
| user_id            	| integer   	| not null, indexed, foreign key 	|
| created_at         	| datetime  	| not null                       	|
| updated_at         	| datetime  	| not null                       	|

* index on user_id

## product_in_cart

| column Name 	| data type 	| details                        	|
|-------------	|-----------	|--------------------------------	|
| id          	| integer   	| not null, primary key          	|
| product_id  	| integer   	| not null, indexed, foreign key 	|
| cart_id     	| integer   	| not null, indexed, foreign key 	|
| amount      	| integer   	| not null                       	|
| created_at  	| datetime  	| not null                       	|
| updated_at  	| datetime  	| not null                       	|

* index on product_id
* index on cart_id

