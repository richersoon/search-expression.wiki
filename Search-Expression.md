A REST API that has search query parameter which give the REST client more flexibility in terms query data by giving them expression with the following rules

- Optional query parameter with field name "searchAnd" or "searchOr"
- Can be 1 or more expression separated by comma
- Has 3 parts: Key, Operation and Value
  - Key
    - The field name found in the response
    - Nested field also supported using `_`, for example find all Purchase Items by "purchase_status" this means you would like to query for PurchaseItem that has Purchase Object that which has Status field<br/>
Purchase Item Response:
```
{
	"id": 1,
	"purchase": {
		"status": "COMPLETED" //to target this field use searchAnd=purchase_status==COMPLETED
	}
}
```


  - Operation can be `<`, `>`, `==`, `!=`
    - `<` use for numbers
    - `>` use for numbers
    - `==` when matching for String it will treat as `wildcards(%value% in SQL)` otherwise it 
is using equal
    - `!=` not equals
  - Value the actual value to search
- Example use: <br/>
I would like to query get products with less than 10 available quantity <br/>
`/products? searchAnd =availableQuantity<10`<br/><br/>
I would like to query get products created between dates <br/>
`/products?searchAnd=createdDate>2019-11-10T21:39:26Z,createdDate<2019-11-15T21:39:26Z`
