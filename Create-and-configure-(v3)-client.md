### Create
Creating the client with a default config (apiUrl, timeouts and etc.)
````c#
var client = new EcwidClient();
````
### Configure the client
Creating the client with a minimal credentials configuration
````c#
var client = new EcwidClient()
{
   Credentials = { ShopId = 123, Token = "test" }
};
````
or with settings object
````c#
var config = new EcwidCredentials { ShopId = 123, Token = "test" };
var client = new EcwidClient().Configure(config);
````
or create a default client and configure (or reconfigure) API settings for it.
````c#
var client = new EcwidClient()
 .Configure(123, "your_orders_auth_key", "read_orders read_catalog");
````
### Reconfigurating settings pattern
````c#
var shops = new List<Shop>();
var client = new EcwidClient();

foreach (var shop in shops)
{
   //configure client, get query builder, set limit, set from date params and get
   var result = await client.Configure(shop.id, shop.order_key)
                            .Orders
                            .Limit(10)
                            .CreatedFrom(DateTime.Now)
                            .GetAsync();
   //other action
}
````