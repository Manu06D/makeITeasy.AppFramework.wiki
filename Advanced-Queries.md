To illustrate the concepts, let's take the following database : a car belongs to a brand which belongs to a country. A country can have several brands and a brand can have multiple cars.

```
+-------------+ 1      1..n  +-------------+ 1    1..n   +-------------+      
|     Car     | ------------ |    Brand    | ----------- |  Country    |      
+-------------+              +-------------+             +-------------+      
```                                                                           