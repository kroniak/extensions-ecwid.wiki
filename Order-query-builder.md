You can get orders from the API with public API methods like _GetOrdersAsync()_ or built in methods like _GetNewOrdersAsync()_:

````c#
var client = new EcwidClient();
            client.Configure(someid, "somekey", "some scope");

// remember you control params yourself in this method, 
// be ready for the http exceptions like 500.
var result = await client.GetOrdersAsync(
    new { created_from = "21.01.2016", limit = 10}
); 
//...
result = await client.GetNewOrdersAsync();
````  
but there are the way to combine and build a query to API like:
````c#
var client = new EcwidClient();
var result = await client.Configure(someid, "somekey", "some scope ")
                         .Orders
                         .CreatedFrom("2015-12-01")
                         .Limit(10)
                         .GetAsync();
//...
````
or the more complex pattern:
````c#
var result = await new EcwidClient()
                .Configure(someid, "somekey") //config the client without scope
                .Orders // get an order query builder for the client
                .PaymentStatuses("PAID") //add some payment statuses
                .PaymentStatuses("REFUNDED") //add more payment statuses. old value is not replaced
                .FulfillmentStatuses("DELIVERED")
                .CreatedFrom(DateTime.Today) // get orders from this date
                .CreatedTo(DateTime.Now) // and to this date
                .Updated("2016-05-01","2016-05-02") //set both @from@ @to@ value to Updated parameters
                .Customer("test@test.ts") // customer search string
                .Keywords("cool phone") // set keywords
                .TotalFrom(100.00)
                .TotalTo(200.00) //set totals
                .PaymentMethod("PayPal") // only PayPal
                .Order(1255) // == this order id
                .Limit(10) // limit one page by this limit
                .Offset(10) // skip 10 orders
                .GetAsync(); // get from API 
// and more more filters