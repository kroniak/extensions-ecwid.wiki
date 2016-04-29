You can get orders from the API with public API methods like _GetOrdersAsync()_ or built in methods like _GetNewOrdersAsync()_:

````c#
var client = new EcwidLegacyClient();
client.Configure(someid, "somekey", "somekey");

// remember you control params yourself in this method, 
// be ready for the http exceptions like 500.
var result = await client.GetOrdersAsync(
    new { from_date = "21.01.2016", limit = 10}
); 
//...
result = await client.GetNewOrdersAsync();
````  
but there are the way to combine and build a query to API like:
````c#
var client = new EcwidLegacyClient();
var result = await client.Configure(someid, "somekey", "somekey")
                   .Orders
                   .FromDate(DateTime.Parse("21.01.2016"))
                   .Limit(10)
                   .GetAsync();
//...
````
or the more complex pattern:
````c#
var result = await new EcwidLegacyClient()
                .Configure(someid, "somekey", "somekey") //config the client
                .Orders // get an order query builder for the client
                .Statuses("ACCEPTED", "NEW") //set both statuses
                .PaymentStatuses("PAID") //add some payment statuses
                .PaymentStatuses("REFUNDED") //add more payment statuses
                .FulfillmentStatuses("SHIPPED")
                .FulfillmentStatuses("DELIVERED")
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
or get and update orders
```c#
var client = new EcwidLegacyClient()
                .Configure(someid, "somekey", "somekey"); //config the client

//get today orders
var orders = await client
                .Orders // get an order query builder for the client
                .FulfillmentStatuses("NEW")
                .FromDate(DateTime.Today) // get orders from this date
                .GetAsync(); // get from API 

IList<int> ids = new List<int>(); 

foreach (var order in orders)
{
   //some checks and get some ids List<int>
    if (order.TotalCost >100.00) ids.Add(order.Number);
}

// mark this orders example @PAID@ and do something with result 
foreach (var id in ids)
{
   var updatedOrders = await client.Orders.Order(id).UpdateAsync("PAID", null, null);
}

//or simple set new status for shipped orders
var deliveredOrders = await client
                .Orders // get an order query builder for the client
                .FulfillmentStatuses("SHEPPED")
                .UpdateAsync(null,"DELIVERED",null);
``` 