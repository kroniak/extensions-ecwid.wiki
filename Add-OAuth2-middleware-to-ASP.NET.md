`PM> Install-Package Ecwid.OAuth2 -Pre` - a pipeline OAuth2 wrapper for ASP.NET Core (aka ASP.NET 5)

To add OAuth2 Ecwid middleware to ASP.NET core in **Startup** class: 

```c#

// This method gets called by the runtime. Use this method to configure the HTTP request pipeline.
public void Configure(IApplicationBuilder app, IHostingEnvironment env, ILoggerFactory loggerFactory)
{
     app.UseEcwidAuthentication(new EcwidOptions
     {
         ClientId = Configuration["Authentication:Ecwid:ClientId"],
         ClientSecret = Configuration["Authentication:Ecwid:ClientSecret"],
         Scope = { "read_store_profile", "read_catalog", "read_orders" }
     });
}
```

Next in your controller in **ExternalLoginCallback ** methods

```c#
[HttpGet]
[AllowAnonymous]
public async Task<IActionResult> ExternalLoginCallback(string returnUrl = null)
{
   var info = await SignInManager.GetExternalLoginInfoAsync();

   //...

   // Sign in the user with this external login provider if the user already has a login.
   var result = await SignInManager.ExternalLoginSignInAsync(info.LoginProvider, info.ProviderKey, isPersistent: false);
   if (result.Succeeded)
   {
     if (info.LoginProvider == "Ecwid")
     {
          var storeId = info.ExternalPrincipal.FindFirstValue(ClaimTypes.NameIdentifier);
          var token = info.ExternalPrincipal.FindFirstValue(EcwidClaimTypes.Token);
          var scope = info.ExternalPrincipal.FindFirstValue(EcwidClaimTypes.Scope);
      }

      return RedirectToLocal(returnUrl);
   }

   //...

   // If the user does not have an account, then ask the user to create an account.

   var email = info.ExternalPrincipal.FindFirstValue(ClaimTypes.Email);
   return View("ExternalLoginConfirmation", new JustEmailViewModel { Email = email });
}
```