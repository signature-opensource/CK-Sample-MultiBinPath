<!-- Generated from Backs.Builder/ckonf.jsonc: do not edit. -->
# The App '$Back1'

Its run time configuration is `appsettings.json`; this document describes it from its content and its compile time choices.

## The projects

- The App: `../Back1.App`
- The Builder: `../Backs.Builder`

## The type set

The types of the Model packages that the App project references (its heads and what they bring).

## The configurable types by package

| Package | Configurable types |
|---|---|
| CK.AppIdentity | DevRunningStatus |
| CK.AppIdentity.Abstractions | AppIdentity |
| CK.AppIdentity.HttpEndpoint | ForwardedHeaders, HttpEndpoint |
| CK.Cris | Cris |
| CK.Cris.Executor | CrisExecutionHost |
| CK.SqlServer.Setup.Model | SqlServer |

## The real objects

### Real object `SqlServer`

Package: `CK.SqlServer.Setup.Model`, type: `CK.Setup.SqlServerConfiguration`

| Key | Value |
|---|---|
| DefaultDatabaseConnectionString | `$SECRET:Backs:Database` (with a development default) |
| Databases | *(contains secrets)* *(default)* |
| GlobalResolution | `false` *(default)* |
| IgnoreMissingDependencyIsError | `false` *(default)* |

## The singletons

### Singleton `AppIdentity`

Package: `CK.AppIdentity.Abstractions`, type: `CK.AppIdentity.AppIdentityConfiguration`

| Key | Value |
|---|---|
| FullName | `Sample/MultiBinPath/$Back1/#Dev` |
| DomainName | *(none)* *(default)* |
| PartyName | *(none)* *(default)* |
| EnvironmentName | *(none)* *(default)* |
| Local | `{"PublicUrl":null,"Features":["HttpEndpoint"]}` |
| Remotes | `{}` *(default)* |
| Tenants | `{}` *(default)* |
| StoreRootPath | *(none)* *(default)* |
| TrashBinRetention | `7.00:00:00` *(default)* |
| StrictConfigurationMode | *(none)* *(default)* |

### Singleton `Cris`

Package: `CK.Cris`, type: `CK.Cris.CrisConfiguration`

| Key | Value |
|---|---|
| Frontiers | *(none)* *(default)* |

### Singleton `CrisExecutionHost`

Package: `CK.Cris.Executor`, type: `CK.Cris.CrisExecutionHostConfiguration`

| Key | Value |
|---|---|
| ParallelRunnerCount | `1` *(default)* |

## The party '$Back1'

- Full name: `Sample/MultiBinPath/$Back1/#Dev`

### Feature `HttpEndpoint`

Package: `CK.AppIdentity.HttpEndpoint`

## The Cris commands

### The commands

| Command | Exposure | Handler |
|---|---|---|
| `Back1.App.IMyCommand` | Public | `Back1.App.MyCommandHandler.Handle` |
| `CK.Cris.AmbientValues.IAmbientValuesCollectCommand` | Public | `CK.Cris.AmbientValues.AmbientValuesService.GetValues` |
| `CK.IO.Actor.IAddMemberToGroupCommand` | Public | `CK.DB.Actor.GroupTable.AddMemberAsync` |
| `CK.IO.Actor.ICheckUserNameAvailabilityCommand` | Public | `CK.DB.Actor.UserTable.CheckUserNameAvailabilityAsync` |
| `CK.IO.Actor.IClearMemberGroupsCommand` | Public | `CK.DB.Actor.UserTable.RemoveFromAllGroupsAsync` |
| `CK.IO.Actor.ICreateGroupCommand` | Public | `CK.DB.Actor.GroupTable.CreateGroupAsync` |
| `CK.IO.Actor.ICreateUserCommand` | Public | `CK.DB.Actor.UserTable.CreateUserAsync` |
| `CK.IO.Actor.IDestroyGroupCommand` | Public | `CK.DB.Actor.GroupTable.DestroyGroupAsync` |
| `CK.IO.Actor.IDestroyUserCommand` | Public | `CK.DB.Actor.UserTable.DestroyUserAsync` |
| `CK.IO.Actor.IGetUserProfileQCommand` | Public | `CK.DB.Actor.UserTable.ReadUserProfileAsync` |
| `CK.IO.Actor.IRemoveAllMembersFromGroupCommand` | Public | `CK.DB.Actor.GroupTable.RemoveAllMembersAsync` |
| `CK.IO.Actor.IRemoveMemberFromGroupCommand` | Public | `CK.DB.Actor.GroupTable.RemoveMemberAsync` |
| `CK.IO.Actor.ISetUserNameCommand` | Public | `CK.DB.Actor.UserTable.UserNameSetAsync` |
| `CK.IO.Authentication.Basic.IBasicLoginCommand` | Public | *not handled* |
| `CK.IO.Authentication.IClearImpersonationCommand` | Public | `CK.Auth.AuthenticationSessionHandlers.HandleAsync` |
| `CK.IO.Authentication.IClearImpersonationOperationCommand` | Internal | *not handled* |
| `CK.IO.Authentication.ICompleteRemoteLoginOperationCommand` | Internal | *not handled* |
| `CK.IO.Authentication.IGetLoginSchemesQCommand` | Public | *not handled* |
| `CK.IO.Authentication.IImpersonateCommand` | Public | `CK.Auth.AuthenticationSessionHandlers.HandleAsync` |
| `CK.IO.Authentication.IImpersonateOperationCommand` | Internal | *not handled* |
| `CK.IO.Authentication.ILogoutSessionCommand` | Public | `CK.Auth.AuthenticationSessionHandlers.HandleAsync` |
| `CK.IO.Authentication.ILogoutSessionOperationCommand` | Internal | *not handled* |
| `CK.IO.Authentication.IOpenSessionOperationCommand` | Internal | *not handled* |
| `CK.IO.Authentication.IRefreshSessionCommand` | Public | `CK.Auth.AuthenticationSessionHandlers.HandleAsync` |
| `CK.IO.Authentication.IRefreshSessionOperationCommand` | Internal | *not handled* |
| `CK.IO.Authentication.IRemoteLoginCallbackCommand` | Public | `CK.Auth.AuthenticationSessionHandlers.HandleAsync` |
| `CK.IO.Authentication.IStartLoginCommand` | Public | `CK.Auth.AuthenticationSessionHandlers.HandleAsync` |
| `CK.IO.Authentication.IStartRemoteLoginOperationCommand` | Internal | *not handled* |
| `CK.IO.User.UserOidc.IGetOidcIdentitiesQCommand` | Public | `CK.DB.User.UserOidc.Package.HandleGetOidcIdentitiesAsync` |
| `CK.IO.User.UserOidc.IUnlinkOidcIdentityCommand` | Public | `CK.DB.User.UserOidc.Package.HandleUnlinkOidcIdentityAsync` |
| `CK.IO.User.UserPassword.IAddPasswordCommand` | Public | `CK.DB.User.UserPassword.Package.HandleAddPasswordAsync` |
| `CK.IO.User.UserPassword.ICreateOrUpdatePasswordCommand` | Public | `CK.DB.User.UserPassword.Package.HandleCreateOrUpdatePasswordAsync` |
| `CK.IO.User.UserPassword.IRemovePasswordCommand` | Public | `CK.DB.User.UserPassword.Package.HandleRemovePasswordAsync` |
| `CK.IO.User.UserPassword.ISetPasswordCommand` | Public | `CK.DB.User.UserPassword.Package.HandleSetPasswordCommandAsync` |

### The events

*(none)*

## The other root keys

The App owns none of them (no configurable type, no structural key): they are the sections that its host reads.

`CK-Monitoring`, `Logging`
