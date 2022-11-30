# 1. Used Database
In this project we are going to use latest version of **PostgreSQL** which is fully object-relational database system

More details about chosen database can be found here: [PostgreSQL Documentation](https://www.postgresql.org/docs/)

# 2. Database ERD Scheme
![dbscheme](https://user-images.githubusercontent.com/46621470/204400193-ffa1f979-8462-48c2-b9f4-e640f2d149ff.png)


# 3. Tables General Description
### Entities tables
 - **user_table** - system users
 - **car** - users cars
 - **role** - users roles
 - **technical_service** - technical service garage to repair cars
 - **tax** - tax to pay
 - **tax_type** - types of taxes
 - **insurance_type** - type of insurance
 - **maintenance_history** - history of car maintenance 
 - **insurance_company** - insurance company providing insurance for car
 - **car_company** - table joining many to many relation between car and insurance company

# 4. Local Database installation with pgAdmin4
 **1. Create local database softserve_car_api**

![database1](https://user-images.githubusercontent.com/46621470/204337355-b02c0322-2232-4df1-b566-250fa7b377ad.PNG)


