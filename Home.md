User table:
1) user_id (Primary Key)- varchar (10) - auto-increment
2) first_name- varchar (20)
3) last_name- varchar (20)
4) email_address- varchar (35)
5) username- varchar (20)
6) password- varchar (8)
7) log_in_date- date
8) log_in_time- time
9) ip_address- varchar (50)

Retailer table:
1) retailer_id (Primary Key)- varchar (10)
2) retailer_name- varchar (35)
3) 

Product table:
1) product_id (Primary Key)- varchar (.....) - unique to every single product- auto-increment
2) product_code- varchar (100)- for different types of products
3) retailer_id (Foreign Key-Retailer table)- varchar (10)
4) product_description- varchar (250)
5) category- varchar (25)
.) department- varchar (25)???
6) original_price- int (10)
7) offer_price- int (10)
8) image_url
9) product_url
10) update- varchar (20)   (available/in-stock or not)

