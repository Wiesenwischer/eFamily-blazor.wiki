
This page covers the steps to add authentication and authorization to eFamily.

> **CONTENT**

- [Setup and configuring Keycloak as identity provider](#setup-and-configuring-keycloak-as-identity-provider)
- [Implementing authentication on eFamily Portal](#implementing-authentication-on-efamily-portal)
  - [Adding the Authorize View](#adding-authorize-view)

## Setup and configuring Keycloak as identity provider

Not documented yet.

## Implementing authentication on eFamily Portal

### Adding Authorize View

With the AuthorizeView component it is easy to selectively display UI content depending on whether the user is authorized or not.  
When the user isn't authorized some common information about eFamily is displayed and a login button is provided to login to the application.  
Once the user is authorized a all features of eFamily are available to the user depending on the role of the current user logged in.

To add the [AuthorizeView](https://docs.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.components.authorization.authorizeview?view=aspnetcore-6.0) component:
- Add a package reference for `Microsoft.AspNetCore.Components.Authorization` to the app's project file
- Add the `Microsoft.AspNetCore.Components.Authorization namespace` to the app's `_Imports.razor` file  
  ```razor
  @using Microsoft.AspNetCore.Components.Authorization
  ```
- Add the `AuthorizeView component` to the `MainLayout.razor` page  
  1//TODO: continue doc  

