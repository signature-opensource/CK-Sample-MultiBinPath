<!-- Generated from Backs.Builder/ckonf.json: do not edit. -->
# The App '$Back2'

Its run time configuration is `appsettings.json`; this document describes it from its content and its compile time choices.

## The projects

- The App: `../Back2.App`
- The Builder: `../Backs.Builder`

## The type set

The types of the Model packages that the App project references (its heads and what they bring).

- Types: `CK.Core.IActivityMonitor, CK.ActivityMonitor (IsContainerConfiguredService|IsScoped)`, `CK.Core.IParallelLogger, CK.ActivityMonitor (IsContainerConfiguredService|IsScoped)`

## The configurable types by package

| Package | Configurable types |
|---|---|
| CK.AppIdentity | DevRunningStatus |
| CK.AppIdentity.Abstractions | AppIdentity |
| CK.AppIdentity.HttpEndpoint | ForwardedHeaders, HttpEndpoint |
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
| FullName | `Sample/MultiBinPath/$Back2/#Dev` |
| DomainName | *(none)* *(default)* |
| PartyName | *(none)* *(default)* |
| EnvironmentName | *(none)* *(default)* |
| Local | `{"PublicUrl":null,"Features":["HttpEndpoint"]}` |
| Remotes | `{}` *(default)* |
| Tenants | `{}` *(default)* |
| StoreRootPath | *(none)* *(default)* |
| TrashBinRetention | `7.00:00:00` *(default)* |
| StrictConfigurationMode | *(none)* *(default)* |

### Singleton `CrisExecutionHost`

Package: `CK.Cris.Executor`, type: `CK.Cris.CrisExecutionHostConfiguration`

| Key | Value |
|---|---|
| ParallelRunnerCount | `1` *(default)* |

## The party '$Back2'

- Full name: `Sample/MultiBinPath/$Back2/#Dev`

### Feature `HttpEndpoint`

Package: `CK.AppIdentity.HttpEndpoint`

## The other root keys

The App owns none of them (no configurable type, no structural key): they are the sections that its host reads.

`CK-Monitoring`, `Logging`
