## The query builder
You can get orders from the API from public API methods like _GetOrdersAsync()_ or _GetNewOrdersAsync()_:

````c#
var client = new EcwidLegacyClient();
client.ConfigureShop(someid, "somekey", "somekey");

// remember you control params yourself in this method, be ready for the http exceptions like 500.
var result = await client.GetOrdersAsync(new { from_date = "21.01.2016", limit = 10}); 
//...
result = await client.GetNewOrdersAsync();
````  
but there are the way to combine and build a query to API like:
````c#
var client = new EcwidLegacyClient();
var result = await client.ConfigureShop(someid, "somekey", "somekey")
                   .Orders
                   .FromDate(DateTime.Parse("21.01.2016"))
                   .Limit(10)
                   .GetAsync();
//...
````
or the more complex pattern:
````c#
var result = await new EcwidLegacyClient()
                .ConfigureShop(someid, "somekey", "somekey") //config the client
                .Orders // get an order query builder for the client
                .Statuses("ACCEPTED", "NEW") //set statuses
                .AddPaymentStatuses("PAID") //add some payment statuses
                .AddPaymentStatuses("REFUNDED") //add more payment statuses
                .AddFulfillmentStatuses("SHIPPED")
                .AddFulfillmentStatuses("DELIVERED")
                .FromDate(DateTime.Today) // get orders from this date
                .ToDate(DateTime.Now) // and to this date
                .CustomerEmail("test@test.ts") // with email ==
                .CustomerId(123) // and id==
                .Date(DateTime.Today) // only places this date 
                .FromOrder(1212) // greater than this order id
                .Order(1255) // == this order id
                .Limit(10) // limit one page by this limit
                .Offset(10) // skip 10 orders
                .GetAsync(); // get from API 
````