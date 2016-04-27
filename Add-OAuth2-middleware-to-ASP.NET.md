### Install
`PM> Install-Package Ecwid.OAuth -Pre` - a pipeline OAuth2 wrapper for ASP.NET Core (aka ASP.NET 5)

### Using
Add OAuth2 Ecwid middleware to ASP.NET Core RC1 in **Startup** class: 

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
If you dont want create a user account based on Ecwid auth result you can disable [AddEmailToClaim] flag in options. The middleware will not request email address from the Ecwid profile and will not add it to the external claim. This case is used when Ecwid OAuth2 needs only for connect shop to your system and for getting token.
```c#
app.UseEcwidAuthentication(new EcwidOptions
{
   ClientId = Configuration["Authentication:Ecwid:ClientId"],
   ClientSecret = Configuration["Authentication:Ecwid:ClientSecret"],
   Scope = { "read_store_profile", "read_catalog", "read_orders" },
   AddEmailToClaim = false
});
```

Next in your controller in **ExternalLoginCallback** methods

```c#
[HttpGet]
[AllowAnonymous]
public async Task<IActionResult> ExternalLoginCallback(string returnUrl = null)
{
   var info = await SignInManager.GetExternalLoginInfoAsync();

   //... some actions

   // Sign in the user with this external login provider if the user already has a login.
   var result = await SignInManager.ExternalLoginSignInAsync(info.LoginProvider, info.ProviderKey, isPersistent: false);
   if (result.Succeeded)
   {
     // get claims from external login info
     if (info.LoginProvider == "Ecwid")
     {
          var storeId = info.ExternalPrincipal.FindFirstValue(ClaimTypes.NameIdentifier);
          var token = info.ExternalPrincipal.FindFirstValue(EcwidClaimTypes.Token);
          var scope = info.ExternalPrincipal.FindFirstValue(EcwidClaimTypes.Scope);
      }
      
      //... some actions
      return RedirectToLocal(returnUrl);
   }

   //... some other actions

   // If the user does not have an account, then ask the user to create an account.
   var email = info.ExternalPrincipal.FindFirstValue(ClaimTypes.Email);
   return View("ExternalLoginConfirmation", new JustEmailViewModel { Email = email });
}
```