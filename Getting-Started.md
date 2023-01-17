## Installation
Checkout the [Powershell Gallery](https://www.powershellgallery.com/packages/TMF/)!

## Importing
You can simply import the module using *Import-Module TMF* if the module has been placed in one of your module directory. (Checkout $env:PSModulePath)
It is also possible to directly import the module using *Import-Module <PATH_TO_MODULE>/TMF/TMF.psd1*

## Authentication
We are using the Microsoft.Graph module to make changes in the targeted Azure AD Tenant. This module also has a sub-module for authentication against Microsoft Graph. You can connect using the following command.
```powershell
PS> Connect-MgGraph -Scopes "User.Read.All", "Group.ReadWrite.All"
```
https://github.com/microsoftgraph/msgraph-sdk-powershell

Please make sure you are connected to the correct Tenant before invoking configurations! 

The required scopes depend on what components (resources) you want to configure.

| Resource                                                         | Required scopes                                                                                                              |
|------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------|
| Groups                                                           | Group.ReadWrite.All, GroupMember.ReadWrite.All                                                                               |
| Users                                                            | User.ReadWrite.All                                                                                                           |
| Named Locations                                                  | Policy.ReadWrite.ConditionalAccess                                                                                           |
| Agreements (Terms of Use)                                        | Agreement.ReadWrite.All                                                                                                      |
| Conditional Access Policies                                      | Policy.ReadWrite.ConditionalAccess, Policy.Read.All, RoleManagement.Read.Directory, Application.Read.All, Agreement.Read.All |
| Entitlement Management (Access Packages, Access Package Catalogs)| EntitlementManagement.ReadWrite.All                                                                                          |
| Administrative Units                                             | AdministrativeUnit.ReadWrite.All, Directory.AccessAsUser.All, RoleManagement.ReadWrite.Directory                             |
| Role Management (assignments, definitions, management policies)  | RoleManagement.ReadWrite.Directory, Directory.AccessAsUser.All, RoleEligibilitySchedule.ReadWrite.Directory,                 |
|                                                                  | RoleAssignmentSchedule.ReadWrite.Directory", "RoleManagementPolicy.ReadWrite.Directory"                                      |
| Policies (authentication/authorization policies)                 | Policy.ReadWrite.AuthenticationMethod, Policy.ReadWrite.Authorization, Policy.ReadWrite.AuthenticationFlows                  |


You can also use *Get-TmfRequiredScope* to get the required scopes and combine it with *Connect-MgGraph*.
```powershell
PS> Connect-MgGraph -Scopes (Get-TmfRequiredScope -All)
```
