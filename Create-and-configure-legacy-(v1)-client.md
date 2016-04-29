### Create
Creating the client with a default config (apiUrl, timeouts and etc.)
````c#
var client = new EcwidLegacyClient();
````
### Configure the client
Creating the client with a minimal credentials configuration
````c#
var client = new EcwidLegacyClient()
{
   Credentials = { ShopId = 123, OrderToken = "test" }
};
````
or with settings object
````c#
var config = new EcwidLegacyCredentials { ShopId = 123, OrderToken = "test" };
var client = new EcwidLegacyClient().Configure(config);
````
or create a default client and configure (or reconfigure) API settings for it.
````c#
var client = new EcwidLegacyClient()
   .Configure(123, "your_orders_auth_key", "your_products_auth_key");
````
### Reconfigurating settings pattern
````c#
var shops = new List<Shop>();
var client = new EcwidLegacyClient();

foreach (var shop in shops)
{
   //configure client, get query builder, set limit, set from date params and get
   var result = await client.Configure(shop.id, shop.order_key, null)
                            .Orders
                            .Limit(10)
                            .FromDate(DateTime.Today)
                            .GetAsync();
   //other action
}
````