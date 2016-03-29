##  Create client
Creating client with default config (apiUrl, timeouts and etc.)
````c#
var client = new EcwidLegacyClient();
````
## Configure client
Creating client with minimal configuration
````c#
var client = new EcwidLegacyClient()
{
    Options = { ShopId = 123, ShopOrderAuthId = "test" }
};
````
or with settings object
````c#
var config = new EcwidLegacyOptions(){ ShopId = 123, ShopOrderAuthId = "test" };
var client = new EcwidLegacyClient().Configure(config);
````
or create default client and configure (or reconfigure) API setting for it.
````c#
var client = new EcwidLegacyClient()
     .ConfigureShop(123, "your_orders_auth_key", "your_products_auth_key");
````
### Reconfigurating settings pattern
````c#
var shops =  new List<Shop>();
var client = new EcwidLegacyClient();

foreach (var shop in shops)
{
    //configure client, get query builder, set limit, set from date params and get
    var result = client.ConfigureShop(shop.id, shop.order_key, null)
                       .Orders
                       .Limit(10)
                       .FromDate(DateTime.Today)
                       .GetAsync();
    //other action
}
````