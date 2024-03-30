For External Users of the business, SQL was used. 

Below are a list of business questions and answers along with screenshots of the outputs. 

A full list of business queries can be found in the `powerbi-data-analytics-queries.sql` file. 

## 1. Print a list of tables 

### Query 
```
SELECT
  table_name
FROM information_schema.tables
WHERE table_schema = 'public' 
AND table_type LIKE 'BASE TABLE';
```

### Output 

## 2. Print a list of columns for each table 

### 2a. orders 

#### Query 
```
SELECT
  column_name 
FROM information_schema.columns
WHERE table_schema = 'public' AND 
table_name = 'orders';
```
#### Output 

### 2b. dim_customer
```
SELECT
  column_name 
FROM information_schema.columns
WHERE table_schema = 'public' AND 
table_name = 'dim_customer';
```
#### Query 


#### Output  

### 2c. dim_date 

#### Query 
```
SELECT
  column_name 
FROM information_schema.columns
WHERE table_schema = 'public' AND 
table_name = 'dim_date';
```

#### Output 

### 2d. dim_store 

#### Query 
```
SELECT
  column_name 
FROM information_schema.columns
WHERE table_schema = 'public' AND 
table_name = 'dim_store';
```
#### Output 

### 2e. dim_product   

#### Query 
```
SELECT
  column_name 
FROM information_schema.columns
WHERE table_schema = 'public' AND 
table_name = 'dim_product';
```

#### Output 

## 3. How many staff are there in UK stores? 

### Query 
```
SELECT
  country_code,
  SUM(staff_numbers) as total_staff

FROM dim_store
WHERE country_code LIKE 'GB'
GROUP BY country_code;
```
### Output 

## 4. Which Month in 2022 had the highest revenue? 

### Query 
```
SELECT 
dt.month_name, 
ROUND(SUM(dp.cost_price * o.product_quantity)::numeric,2) AS total_sales
FROM orders o  

JOIN 
	dim_product dp ON 
		o.product_code = dp.product_code 
		
JOIN 
	dim_date dt ON 
		o.order_date = dt.date
		
WHERE dt.year = 2022
GROUP BY dt.month_name 
ORDER BY total_sales DESC; 
```
### Output 

## 5. Which German store type had the highest revenue for 2022? 

### Query 

```
SELECT
ds.store_type,
ds.country_code,
dt.year,
ROUND(SUM(dp.cost_price * o.product_quantity)::numeric,2) AS total_sales

FROM orders o  
JOIN 
	dim_product dp ON 
		o.product_code = dp.product_code 		
JOIN 
	dim_store ds ON 
		o.store_code = ds.store_code 
JOIN 
	dim_date dt ON 
		o.order_date = dt.date
WHERE ds.country_code = 'DE' AND dt.year = 2022
GROUP BY ds.store_type, ds.country_code, dt.year
ORDER BY total_sales DESC; 
```

### Output 

## 6. Create a view where the rows are the store types and the columns are the total sales, percentage of total sales and the count of orders

### Query 

```
CREATE VIEW business_sales_summary AS
SELECT 
ds.store_type,
ROUND(SUM(dp.cost_price * o.product_quantity)::numeric,2) AS total_sales,
ROUND(CAST(COUNT(*) AS NUMERIC) / CAST((SELECT COUNT(*) FROM orders) AS NUMERIC) * 100, 2) as "percentage_total(%)",
COUNT(*) AS count_of_orders
-- optional columns for debugging 
--(SELECT COUNT(*) FROM orders) AS order_count,
--COUNT(*) / (SELECT COUNT(*) FROM orders) AS orders_count

FROM orders o 

JOIN 
	dim_product dp ON 
		o.product_code = dp.product_code 
		
JOIN 
	dim_date dt ON 
		o.order_date = dt.date
JOIN 
	dim_store ds ON 
		ds.store_code = o.store_code
GROUP BY ds.store_type
ORDER BY total_sales DESC; 

```

### Output 

## 7. Which product category generated the most profit for the "Wiltshire, UK" region in 2021?

### Query 

```
SELECT 
dt.year, 
ds.full_region,
dp.category,
ROUND(SUM(dp.cost_price * o.product_quantity)::numeric,2) AS total_sales

FROM orders o  

JOIN 
	dim_product dp ON 
		o.product_code = dp.product_code 
		
JOIN 
	dim_date dt ON 
		o.order_date = dt.date
JOIN 
	dim_store ds ON 
		ds.store_code = o.store_code
WHERE dt.year = 2021 AND ds.full_region = 'Wiltshire, UK'
GROUP BY dt.year, dp.category, ds.full_region 
ORDER BY total_sales DESC; 

```

### Output 




