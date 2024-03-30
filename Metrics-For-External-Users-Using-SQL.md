For External Users of the business, SQL was used. 

Below are a list of business questions and answers along with screenshots of the outputs. 

A full list of business queries can be found in the [`powerbi-data-analytics-queries.sql`](https://github.com/WayneRose-95/powerbi-data-analytics-report/blob/main/powerbi-data-analytics-queries.sql) file. 

The raw outputs of these queries can be found in the [`query_csvs`](https://github.com/WayneRose-95/powerbi-data-analytics-report/tree/main/query_csvs) folder. 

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
![list_of_tables](https://github.com/WayneRose-95/powerbi-data-analytics-report/assets/89411656/649dce13-f65e-4dd9-9334-05d8ae4ad265)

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
![list_of_orders_columns](https://github.com/WayneRose-95/powerbi-data-analytics-report/assets/89411656/cb241bdc-04fd-4d08-a3b4-1adad64ab9c0)


### 2b. dim_customer

#### Query 
```
SELECT
  column_name 
FROM information_schema.columns
WHERE table_schema = 'public' AND 
table_name = 'dim_customer';
```

#### Output  
![list_of_dim_customer_columns](https://github.com/WayneRose-95/powerbi-data-analytics-report/assets/89411656/258b29b8-de47-402e-be76-7812851117de)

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
![list_of_dim_date_columns](https://github.com/WayneRose-95/powerbi-data-analytics-report/assets/89411656/c5f75ae8-3e50-4989-9f2c-b15a2a00ed3e)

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
![list_of_dim_store_columns](https://github.com/WayneRose-95/powerbi-data-analytics-report/assets/89411656/1efc1a29-9681-4434-aa14-8d2fbda2c030)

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
![list_of_dim_product_columns](https://github.com/WayneRose-95/powerbi-data-analytics-report/assets/89411656/4f405ae2-83b1-482d-a75c-d1e5d96e4fb8)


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
![Number of Staff Query](https://github.com/WayneRose-95/powerbi-data-analytics-report/assets/89411656/71972c65-916c-48be-a26f-6b0c8a9098e8)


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
![highest_revenue_2022_query](https://github.com/WayneRose-95/powerbi-data-analytics-report/assets/89411656/8f3dd425-754f-4f09-83aa-0ff8d442575f)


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

![list_of_german_stores_revenue](https://github.com/WayneRose-95/powerbi-data-analytics-report/assets/89411656/32a6bd8b-dc98-4848-b48b-9e7a7160f6f8)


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

![create_view_query](https://github.com/WayneRose-95/powerbi-data-analytics-report/assets/89411656/c4b6cd2f-19a2-4a79-9f76-49f3cb10cd30)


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

![product_category_wiltshire_query](https://github.com/WayneRose-95/powerbi-data-analytics-report/assets/89411656/91d3f3a1-6fa4-4f67-a4c0-fe682de234a0)


