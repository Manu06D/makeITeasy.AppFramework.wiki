To illustrate some concepts, let's take the following database : a car belongs to a brand which belongs to a country. A country can have several brands and a brand can have multiple cars.

```
+--------------+ 1     1..n  +-------------+ 1    1..n   +--------------+         
|     Car      |------------ |    Brand    | ----------- |  Country     |         
|              |             |             |             |              |         
| Id           |             | Name        |             |  Id          |         
| Name         |             | Logo        |             |  CountryCode |         
| ReleaseYear  |             | CountryId   |             |  Name        |         
| BrandId      |             |             |             +--------------+         
| CreationDate |             +-------------+                                      
|              |                                                                  
+--------------+                                                                  
```                                                                           
**Include**

Query can specify if it expects to get children from the request

`await carService.QueryAsync(new BaseCarQuery() { IncludeStrings = new List<string>() { "Brand.Country" } });`

will produce 

```
SELECT "c"."ID", "c"."BrandId", "c"."CreationDate", "c"."Name", "c"."ReleaseYear", "b"."ID", "b"."CountryID", , "b"."Logo", "b"."Name", "c0"."ID", "c0"."CountryCode", "c0"."Name"
FROM "Car" AS "c"
INNER JOIN "Brand" AS "b" ON "c"."BrandId" = "b"."ID"
INNER JOIN "Country" AS "c0" ON "b"."CountryID" = "c0"."ID"
```

**Projection**

Projection is used for mapping a database entity to another object. Projection will only take properties that are useful for the mapping, ignoring the other. 

SmallCarInfo is a class with only ID and Name as properties. The sql query is :

`carService.QueryWithProjectionAsync<SmallCarInfo>(new BaseCarQuery() { });`

```
SELECT "c"."ID", "c"."Name" FROM "Car" AS "c"
```

**Projection with functions**

Previously, the framework starts to show a beginning of intelligence. We can introduce function to add more consistency. 


**Counting**

`await carService.QueryAsync(new BaseCarQuery(), includeCount: true);`

The request will produce 2 sql requests, one for count, the other for data

```
SELECT COUNT(*) FROM "Car" AS "c"
SELECT "c"."ID", "c"."BrandId", "c"."CreationDate", "c"."LastModificationDate", "c"."Name", "c"."ReleaseYear" FROM "Car" AS "c"
```