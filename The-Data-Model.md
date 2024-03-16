The Data Model consists of five tables linked together within a star-schema model. 

![The Data Model](https://github.com/WayneRose-95/powerbi-data-analytics-report/assets/89411656/15627c98-c25a-4337-816c-27bfdea78fd4)

| Table Name        | Description | 
| :---------------- | :------: | 
| Orders       |  A table which represents every single order from each customer across all regions    | 
| Stores           |   A table which houses data regarding stores, their location and their type   | 
| Products    |  A table which contains data regarding the products that the business sells  | 
| DateTimes |  A table which represents the dates and times in which purchases were made  | 
| Customers |  A table which contains information on the customers who have made purchases with the business        |

Where the `Orders` table is a fact table, surrounded by the other four dimension tables shown above. 

Each dimension table has a one-to-many relationship to the fact table. 