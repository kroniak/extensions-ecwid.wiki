## Extensions for Ecwid - C# Ecwid client

C# Ecwid client is a modern, asynchronous, fast, testable client for [Ecwid API](https://developers.ecwid.com/api-documentation)

````c#
var client = new EcwidLegacyClient();
var result = client.ConfigureShop(someid, some_orders_key, some_products_key)
                   .Orders
                   .Limit(10)
                   .FromDate(DateTime.Today)
                   .AddPaymentStatuses("PAID")
                   .GetAsync();
````
### Install
`PM> Install-Package Ecwid -Pre` - services and models

`PM> Install-Package Ecwid.OAuth2 -Pre` - a pipeline O2Auth  wrapper for ASP.NET Core (aka ASP.NET5) and ASP.NET 4

### Ecwid API
This repo contains models and services C# classes for the Ecwid API v1 and v3.

You can learn about v1 (Legacy) API:
- Orders API [here](https://help.ecwid.com/customer/en/portal/articles/1166917-legacy-order-api)
- Products API [here](https://help.ecwid.com/customer/en/portal/articles/1163920-legacy-product-api)
- Instant Order Notifications API [here](https://help.ecwid.com/customer/en/portal/articles/1167200-instant-order-notifications-api)

You can learn abount v3 (general) API [here](https://developers.ecwid.com/api-documentation)