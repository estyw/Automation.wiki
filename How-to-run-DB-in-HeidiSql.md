* Open HeidiSQL,
* Under public choose testes,  
* Enter a query:

#  SELECT email,type_id,COUNT(1)
# FROM tests
# JOIN users ON tests.user_id=users.id
# GROUP BY email,type_id

> SELECT * from tests
WHERE user_id = 1

