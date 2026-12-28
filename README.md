# My ITI learning journey

Professional Development, Business Intelligence and CRM labs from my time at ITI. A good place to start is a question from the sales warehouse. If an order is placed on 31 January and shipped on 2 February, which month gets the sale?

## Three places to start

### 1. Count a sale by two different dates

Open [the SQL Server star schema](BI/Datawarehouse/Day01/star_schema.sql) and start at `fact_sales`. Both `order_date_key` and `ship_date_key` reference `dim_date`. One calendar plays two roles, so a report can group the same sale by January orders or February shipments without storing it twice.

Run the schema once in an empty practice database. This query shows the two joins. The script creates tables only, so an empty result is expected before loading data.

```sql
SELECT s.order_id, ordered.full_date AS ordered_on,
       shipped.full_date AS shipped_on, s.sales
FROM fact_sales AS s
JOIN dim_date AS ordered ON ordered.date_key = s.order_date_key
JOIN dim_date AS shipped ON shipped.date_key = s.ship_date_key;
```

Next, read [the Snowflake exercise](BI/Datawarehouse/Day03/ETL-with-snowflake-sql.sql) to see dates from both columns combined into a calendar. The [Pentaho labs](BI/Datawarehouse/ETL-With%20pentaho/) separate staging, core loads and last-load tracking. These use their own environments and connections.

### 2. Follow a student request in C#

In the .NET 10 Web API lab, start at [`GET /api/Students/all`](Professional-Development/Programming/WebAPIs/Day02/Day02/Day02/Controllers/StudentsController.cs). [The service](Professional-Development/Programming/WebAPIs/Day02/Day02/Day02/Services/StudentService.cs) loads the department with the students. [The mapping profile](Professional-Development/Programming/WebAPIs/Day02/Day02/Day02/Mappings/MappingConfig.cs) copies its name into `DeptName` so the client can display it without a second request.

### 3. Watch a course fill up in Angular

Compare [the course component](Professional-Development/Programming/Angular/Course-lab/course-app/src/app/components/courses/courses.ts) with [its template](Professional-Development/Programming/Angular/Course-lab/course-app/src/app/components/courses/courses.html). Registering subtracts one seat in memory. At zero, the button changes to **Join Waitlist** and becomes disabled. There’s no waitlist submission.

One setup gap in this Angular 21 exercise is the category selector. The template binds `selectedCategoryId` and calls `onCategoryChange()`, while the class has no such property and expects an argument. Read the pair together before trying to build this lab.

## CRM and further reading

The [CRM join-date exercise](CRM/iti_JoinDateValidation.js.txt) compares calendar days after resetting the time to midnight. It clears a past date and has a separate handler to lock the field outside the create form. The functions expect a Dynamics form context.

My [Professional Development notes](Professional-Development/) also cover operating systems, networking, C++, C#, object-oriented programming, data structures and soft skills. Each lab stands on its own.
