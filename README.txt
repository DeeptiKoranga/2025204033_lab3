TASK 9 ASSUMPTIONS 
"customer.satisfaction": { $exists: true }  excludes documents that do not have the field.
{saleDate: { $gte: ISODate("2015-01-01") }  Use saleDate as the order date field and considers only saleDate >= 2015-01-01.




