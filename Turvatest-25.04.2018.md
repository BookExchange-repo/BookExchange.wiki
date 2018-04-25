1. We can recreate the same SQL injection technique provided in the slides:
https://bookmarket.online:18081/api/books/getall?city=&conditiondesc=4%20OR%201=1&genreid=&language=[1].
Java Persistance Access (JPA) works and protects against SQL attack. If it would not, we would see the result similar to page https://bookmarket.online:18081/api/books/getall?city=&conditiondesc=&genreid=&language=[1], because it should show all books despite their conditions.

2. Similarly, we can try: https://bookmarket.online:18081/api/books/getinfoid?id=3%20OR%201=1 instead of https://bookmarket.online:18081/api/books/getinfoid?id=3, which results in 400 error (Bad Request). 