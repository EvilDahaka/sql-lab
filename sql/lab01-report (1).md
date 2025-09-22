# Лабораторна робота 1. Робота з СУБД PostgreSQL та основи SQL

## Загальна інформація

**Здобувач освіти:** [Лешо Давид Сергійович]
**Група:** [32]
**Обраний рівень складності:** [1/2]
**Посилання на проєкт:** [https://supabase.com/dashboard/project/viscwgxwcrvejqevzeee/sql/b7cb41e1-a0a6-4605-815f-bd5f4627237f]

## Виконання завдань

### Список таблиць

```sql
-- Запит для отримання списку таблиць
SELECT table_name
FROM information_schema.tables
WHERE table_schema = 'public'
ORDER BY table_name;
```

Результат: У базі даних створено 8 основних таблиць: categories, customers, employees, order_items, orders, products, regions, suppliers.

![скріншот](images/sql41.png)

...


### Отримати всі записи з таблиці customers.

```sql
SELECT * FROM customers;
```
![скріншот](images/sql1.png)

Результат: Отримано 15 записів клієнтів, включаючи як фізичних осіб, так і юридичні особи з різних міст України.



### Вивести тільки назви товарів і їхні ціни з таблиці products
```sql
-- ім'я та ціна з товарів
SELECT product_name, unit_price FROM products;
```
![скріншот](images/sql2.png)
Результат: З таблиці виведено тільки ціна та назва

### Показати контактні дані всіх співробітників (ім'я, прізвище, телефон, email)
```sql 
--контактні дані робітників
SELECT first_name, last_name, middle_name, phone, email FROM employees;
```
![скріншот](images/sql3.png)
Результат: Виведені контактні дані співробітників(ім,прізвище,телефон,email)

### Знайти всіх клієнтів з міста Київ
```sql
--всі дані покупців де місто Київ
SELECT * FROM customers where city = 'Київ';
```
![скріншот](images/sql4.png)
Результат: Виведно тільки робітники з міста Київ

### Вивести товари, які коштують більше 25000 грн
```sql
--товари, ціна яких > 2500
SELECT product_name FROM products where unit_price > 25000;
```
![скріншот](images/sql5.png)
Результат: Виведено інформацію про товари яких ціна більше за 2500

### Показати всі замовлення зі статусом 'delivered
```sql
-- замовлення із статусом delivered
SELECT * FROM orders where order_status = 'delivered';
```
![скріншот](images/sql6.png)
Результат: Показано сві замовлення із статусом delivered

### Знайти співробітників, які працюють у відділі продажів (посада містить слово "продаж")
```sql
-- співробітників, які працюють у відділі продажів
SELECT * FROM employees where title ILIKE '%продаж%';
```
![скріншот](images/sql7.png)
Результат: Знайдено співробітників, які працюють у відділі продажів

### Відсортувати товари за зростанням ціни
```
--Відсортувати товари за зростанням ціни
SELECT * FROM products ORDER BY unit_price ASC;
```
![скріншот](images/sql8.png)
Результат: Відсортовані товари за зростанням ціни

### Показати клієнтів в алфавітному порядку за іменем контактної особи
```sql
--показати клієнтів в алфавітному порядку за іменем контактної особи
SELECT * FROM customers ORDER BY contact_name ASC;
```
![скріншот](images/sql9.png)
Результат: Показано клієнтів в алфавітному порядку за іменем контактної особи

### Вивести замовлення від найновіших до найстаріших
```sql
--Вивести замовлення від найновіших до найстаріших
SELECT * FROM orders ORDER BY order_date DESC;
```
![скріншот](images/sql10.png)
Результат: Виведено замовлення від найновіших до найстаріших

### Показати перші 10 найдорожчих товарів
```sql
--10 найдорожчиш товарів
SELECT * FROM products ORDER BY unit_price DESC LIMIT 10;
```
![скріншот](images/sql11.png)
Результат: Показано перші 10 найдорожчих товарів

### Вивести 5 останніх замовлень (за датою)
```sql
--Вивести 5 останніх замовлень (за датою)
SELECT * FROM orders ORDER BY order_date DESC LIMIT 5;
```
![скріншот](images/sql12.png
Результат: Виведено 5 останніх замовлень 

### Отримати перших 8 клієнтів в алфавітному порядку
```sql
--Отримати перших 8 клієнтів в алфавітному порядку
SELECT * FROM customers ORDER BY contact_name ASC LIMIT 8;
```
![скріншот](images/sql13.png)
Результат: Отримано перші 8 клієнтів 



### Рівень 2

### Пошук за зразком з LIKE

### Знайти всіх клієнтів, чиї імена починаються на "Іван"
```sql 
--Знайти всіх клієнтів, чиї імена починаються на "Іван
SELECT * FROM customers WHERE contact_name LIKE 'Іван%';
```
![скріншот](images/sql14.png)
Результат: Було знайдено всіх клієнтів, чиї імена починаються на 'Іван'

### Вивести товари, в назві яких є слово "phone" або "телефон"
```sql
-- вивести товари, де в назві є 'phone' або 'телефон'
SELECT * FROM products WHERE product_name ILIKE '%phone%' OR product_name ILIKE '%телефон%';
```
![скріншот](images/sql15.png)
Результат: Було виведено усі товари, в назві яких є слово 'phone' або 'телефон'

### Самостійно: Придумати та виконати 3 власні запити з використанням LIKE для пошуку за різними зразками
```sql
-- прізвище робітників прізвище яких закінчується на 'енко'
SELECT * FROM employees WHERE last_name LIKE '%енко';
```
![скріншот](images/sql16.png)
Результат: Виведено інформацію про робітників, прізвище яких закінчується на 'енко'


```sql
-- email покупців на '@gmail.com'
SELECT * FROM customers WHERE email LIKE '%@gmail.com';
```
![скріншот](images/sql17.png)
Результат: Виведено покупців чиї email закінчується на '@gmail.com'

```sql
--товари в назві яких є слово Samsung
SELECT * FROM products WHERE product_name ILIKE '%Samsung%';
```
![скріншот](images/sql18.png)
Результат: Виведено товари в назві яких є слово Samsung

### Логічні оператори AND, OR, NOT

### Знайти товари дорожчі за 15000 грн і дешевші за 50000 грн.
```sql
--Знайти товари дорожчі за 15000 грн і дешевші за 50000 грн
SELECT * FROM products WHERE unit_price >1500 AND unit_price <5000;
```
![скріншот](images/sql19.png)
Результат: Знайдено товари дорожчі за 1500 грн і дешевші за 5000 грн

### Самостійно: Створити 4 власні запити з комбінаціями логічних операторів для різних таблиць

```sql
-- покупці не з міста Київ
SELECT * FROM customers WHERE NOT city = 'Київ';
```
![скріншот](images/sql20.png)
Результат: Виведено покупців не з міста Київ

```sql
-- замовлення статус яких 'в очікувані' або в 'відправлені'
SELECT * FROM orders WHERE order_status = 'shipped' OR order_status = 'pending';
```
![скріншот](images/sql21.png)
Результат: Виведено замовлення статус яких в очікувані або відправлені

```sql
-- Товари, які НЕ зняті з виробництва
SELECT * FROM products WHERE NOT discontinued;
```
![скріншот](images/sql22.png)
Результат: Виведено товари, які НЕ зняті з виробництва

```sql
-- вибрати всі замовлення, які мають статус "delivered" або "processing"
-- і місце доставки не Київ
SELECT * FROM orders WHERE (order_status = 'delivered' OR order_status = 'processing') AND NOT ship_city = 'Київ';
```
![скріншот](images/sql23.png)
Результат: Вибрано всі замовлення, які мають статус "delivered" або "processing" і місце доаставки не Київ

### Оператори IN, BETWEEN, IS NULL

### Вивести клієнтів з міст Київ, Харків, Одеса, Дніпро

```sql
--Клієнти з міст Київ, Харків, Одеса, Дніпро
SELECT * FROM customers WHERE city IN ('Київ', 'Харків', 'Одеса', 'Дніпро');
```
![скріншот](images/sql24.png)
Результат: Виведено клієнтів з міст Київ, Харків, Одеса, Дніпро

### Знайти товари в ціновому діапазоні від 10000 до 30000 грн

```sql
--товари від 10000 до 30000 грн
SELECT * FROM products WHERE unit_price BETWEEN 10000 AND 30000;
```
![скріншот](images/sql25.png)
Результат: Знайдено усі товарии в ціновому діапазоні від 10000 до 30000 грн

### Самостійно: Придумати та виконати по 2 запити для кожного оператора (IN, BETWEEN, IS NULL/IS NOT NULL)

### IN
```sql
--IN
--замовлення які відправляються через служби доставки "Нова пошта" або "Укр Пошта"
SELECT * FROM orders WHERE ship_via IN ('Нова Пошта', 'УкрПошта');
-- товари з категорією id
SELECT * FROM products WHERE category_id IN (2, 3, 5);
```
![скріншот](images/sql26.png)
![скріншот](images/sql27.png)
Результат: З використанням IN було виведено замовлення, які відправляються через служби доставки "Нова пошта" або "Укр Пошта" і товари з категорією id

### BETWEEN
```sql
--BETWEEN
-- товари за ціною між
SELECT * FROM products WHERE unit_price BETWEEN 500 AND 1500;
```
![скріншот](images/sql28.png)
Результат: Виведено товари за ціною між 500 і 1500

```sql
-- вибирає всі товари з order_items де unit_price від 5000 до 20000.
SELECT * FROM order_items WHERE unit_price BETWEEN 5000 AND 20000;
```
![скріншот](images/sql29.png)
Результат: Вибрано всі товари з order_items де unit_price від 5000 до 20000

## IS NULL/IS NOT NULL
```
-- перший вибирає всі записи з таблиці customers, де значення company_name NULL
-- другий запит вибирає де NOT NULL
```

```sql
SELECT * FROM customers WHERE company_name IS NULL;
SELECT * FROM customers WHERE company_name IS NOT NULL;
```
![скріншот](images/sql30.png)
Результат: перший запит вибирає всі записи з таблиці, де значення company_name NULL, другий запит вибирає де NOT NULL


### Комбінування умов:
Самостійно: Створити 5 складних запитів, які поєднують різні типи умов (LIKE + AND/OR, BETWEEN + IN, тощо)

```
--Товари від 10000 до 30000 з категорії 2 або 3
SELECT * FROM products WHERE unit_price BETWEEN 10000 AND 30000 AND category_id IN (2, 3);
```
![скріншот](images/sql31.png)
Результат: Виводить товари  від 10000 до 30000 з категорії 2 або 3

```sql
-- Клієнти, чиї імена закінчуюься на "ич" або "вна" та з Києва
SELECT * FROM customers WHERE (contact_name LIKE '%ич' OR contact_name LIKE '%вна') AND city = 'Київ';
```
![скріншот](images/sql32.png)
Результат: Виводить клієнтів, чиї імена закінчуюься на "ич" або "вна" та з Києва

```sql
--Товари з назвою "phone", але ціна менше 40000
SELECT * FROM products WHERE product_name ILIKE '%phone%' AND unit_price < 40000;
```
![скріншот](images/sql33.png)
Результат: Виводить товари з назвою phone, але ціна менше 40000

```sql
--Співробітники, у яких ім'я закінчується на 'енко' і працюють у менеджером
SELECT * FROM employees WHERE last_name LIKE '%енко' AND title ILIKE '%менеджер%';
```
![скріншот](images/sql34.png)
Результат: Виведено робітників у яких ім'я закінчується на 'енко' і працюють у менеджером

```sql
--замовлення через Делівері або САТ, які вже доставлені
SELECT * FROM orders WHERE ship_via IN ('Делівері', 'САТ') AND order_status = 'delivered';
```
![скріншот](images/sql35.png)
Результат: Виведно замовлення через Делівері або САТ, які вже доставлені


### Складне сортування та пагінація
Самостійно: Написати 3 запити з сортуванням за кількома полями та 2 запити з використанням OFFSET для пагінації

```sql
--Сортування за кількома полями: ціна зростає, назва по алфавіту
SELECT * FROM products ORDER BY unit_price ASC, product_name ASC;
```
![скріншот](images/sql36.png)
Результат: Сортує за кількома полями: ціна зростає, назва по алфавіту

```sql
--Клієнти: місто по алфавіту,ім’я
SELECT * FROM customers ORDER BY city ASC, contact_name ASC;
```
![скріншот](images/sql37.png)
Результат: Виводить клієнтів: місто по алфавіту, потім ім’я

```sql
--Сортує товари спочатку за категорією, потім за unit_price за зростанням
SELECT * FROM products ORDER BY category_id ASC, unit_price ASC;
```
![скріншот](images/sql38.png)
Результат: Сортує товари спочатку за категорією, потім за unit_price за зростанням

```sql
--Перші 5 клієнтів (перша сторінка)
SELECT * FROM customers ORDER BY contact_name ASC LIMIT 5 OFFSET 0;
```
![скріншот](images/39.png)
Результат: Перші 5 клієнтів

```sql
--Наступні 5 клієнтів (друга сторінка)
SELECT * FROM customers ORDER BY contact_name ASC LIMIT 5 OFFSET 5;
```
![скріншот](images/40.png)
Результат: Виводить 5 клієнтів починаюти з п'яти





## Висновки

**Самооцінка**: [4]

**Обгрунтування**: Я реалізував запити рівня 1 та 2, використовуючи оператори SELECT, WHERE, LIKE, ILIKE, AND, OR, NOT, IN, BETWEEN, IS NULL, ORDER BY, LIMIT та інші. Навчився працювати з базою даних у Supabase, освоїв запуск окремих SQL-запитів.Результати відповідають умовам завдань,під час роботи траплялися помилки в синтаксисі (наприклад, неправильна назва стовпця або використання AND замість OR). Креативний рівень (рівень 3) я не виконував, тому оцінюю свою роботу не на максимальний бал, а на 4
