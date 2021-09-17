## users
| column Name     	| data type 	| details                     	|
|-----------------	|-----------	|-----------------------------	|
| id              	| integer   	| not null, primary key       	|
| email           	| string    	| not null, indexed, unique   	|
| username        	| string    	| not null, indexed, unique,  	|
| password_digest 	| string    	| not null                    	|
| session_token   	| string    	| not null, indexed,unique    	|
| created_at      	| datetime  	| not null                    	|
| updated_at      	| datetime  	| not null                    	|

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

| column Name 	| data type 	| details               	|
|-------------	|-----------	|-----------------------	|
| id          	| integer   	| not null, primary key 	|
| user_id     	| integer   	| not null              	|
| product_id  	| integer   	| not null, indexed     	|
| body        	| text      	| not null              	|
| rating      	| integer   	| not null              	|
| created_at  	| datetime  	| not null              	|
| updated_at  	| datetime  	| not null              	|

## Cart

| column Name 	| data type 	| details               	|
|-------------	|-----------	|-----------------------	|
| id          	| integer   	| not null, primary key 	|
| user_id     	| integer   	| not null              	|
| product_id  	| integer   	| not null, indexed     	|
| amount      	| integer   	| not null              	|
| created_at  	| datetime  	| not null              	|
| updated_at  	| datetime  	| not null              	|



