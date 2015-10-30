## Exceptionless .NET Client Configuration

The following sections will walk you through configuring Exceptionless to fit your specific requirements. The sections below assume that you already have an Exceptionless Api Key. You can find your Exceptionless Api Key by clicking on your project in the project list. Next, click on the `Api Keys` tab to see your projects Api Keys.

## Index
* [ExceptionlessClient Configuration](#exceptionlessclient-configuration)
* [Exceptionless Portable Class Library (PCL) Configuration](#exceptionless-portable-class-library-pcl-configuration)
* [Using a Custom Event Queue Folder](#using-a-custom-event-queue-folder)
* [WCF Configuration](#wcf-configuration)
* [Disabling Exceptionless During Testing](#disabling-exceptionless-during-testing)
* [Custom Config Settings](#custom-config-settings)
* [Adding Static Extended Data Values with Every Report](https://github.com/exceptionless/Exceptionless.Net/wiki/Configuration#adding-static-extended-data-values-with-every-report)
* [Adding Custom Tags with Every Report](#adding-custom-tags-with-every-report)
* [Enabling Trace Message Collection](#enabling-trace-message-collection)
* [Self Hosted Options](#self-hosted-options)

***
***

### ExceptionlessClient Configuration
The examples below will show you the various ways (configuration file, attributes or code) the ExceptionlessClient may be configured. Please note that the package (Ex. `Exceptionless.WebApi`) you are using will contain a detailed read me with the best way to configure the ExceptionlessClient for your specific platform.

#### Config File
Exceptionless can be configured using a config section in your web.config or app.config depending on what kind of project you have. Installing the correct NuGet package should automatically add the necessary configuration elements. It should look like this:

```csharp
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <configSections>
    <section name="exceptionless" type="Exceptionless.ExceptionlessSection, Exceptionless.Extras" />
  </configSections>
  <!-- attribute names are cases sensitive, must specify a path that you have write access to -->
  <exceptionless apiKey="API_KEY_HERE" enableLogging="true" logPath="C:\log.txt" />
  ...
  <system.webServer>
    <validation validateIntegratedModeConfiguration="false" />
    <modules>
      <remove name="ExceptionlessModule" />
      <add name="ExceptionlessModule" type="Exceptionless.Mvc.ExceptionlessModule, Exceptionless.Mvc" />
    </modules>
    ...
  </system.webServer>
</configuration>
```

#### Attribute
You can also configure Exceptionless using attributes like this:
```csharp
using Exceptionless.Configuration;
[assembly: Exceptionless("YOUR_API_KEY")]
```
The Exceptionless assembly attribute will only be picked up if it’s defined in the entry or calling assembly. If you have placed the above attribute in different location you’ll need to call the method below during startup.
```csharp
using Exceptionless;
ExceptionlessClient.Default.Configuration.ReadFromAttributes(typeof(MyClass).Assembly)
```
#### Code
```csharp
using Exceptionless;

var client = new ExceptionlessClient(c => {
    c.ApiKey = "YOUR_API_KEY";
    c.SetVersion(version);
});

// You can also set the api directly on the default instance.
ExceptionlessClient.Default.Configuration.ApiKey = "YOUR_API_KEY"
```

***

### Exceptionless Portable Class Library (PCL) Configuration
If you are using only the `Exceptionless.Portable` package, you’ll need to configure exceptionless via attribute config or code. If you choose the attribute method, you’ll need to read the configuration on startup.
```csharp
using Exceptionless;
ExceptionlessClient.Default.Configuration.ReadFromAttributes(typeof(MyClass).Assembly)
```
You will also need to wire up to any error handlers as the `Exceptionless` PCL package doesn’t know what platform you are running on.

It’s also worth noting that when using the `Exceptionless` PCL package you will the very basic feature set:

1. Basic stacking of exceptions. PCL libraries don’t have access to an errors stack frames so they can’t be broken down.
1. Basic `ISubmissionClient` that doesn’t support proxies.
1. No Environmental Information will be sent.
For these reasons if you are on a known platform then use the platform specific package to save you time configuring while giving you more contextual information.

***

### Using a Custom Event Queue Folder
By default the Exceptionless client stores events in an isolated storage folder. If you want to change it to use a different folder, then you can use the `storagePath` attribute or call `UseFolderStorage`. Please make sure that whatever identity the application is running under has full permissions to that folder.
#### Configuration File
```csharp
<exceptionless apiKey="YOUR_API_KEY" storagePath="C:\ExceptionlessEvents" />
```
#### Code
```csharp
using Exceptionless;
ExceptionlessClient.Default.Configuration.UseFolderStorage("C:\\ExceptionlessEvents");
```
You can also use in memory storage, this is recommended for high throughput logging scenarios. The client will store events in memory instead of serializing the events to disk, but at the expense that any unsubmitted events will be lost on application exit.
```csharp
using Exceptionless;
ExceptionlessClient.Default.Configuration.UseInMemoryStorage();
```

***

### WCF Configuration
You can also configure exceptionless to capture all WCF exceptions following the steps below.

1. Install the [Exceptionless.Web NuGet package](http://www.nuget.org/packages/Exceptionless.Web/).
1. Configure your Api Key (see the previous section).
1. Add the ExceptionlessWcfHandleErrorAttribute to your WCF Classes.
```csharp
using Exceptionless.Web;
[ExceptionlessWcfHandleErrorAttribute]
```

***

### Offline storage
Events can also be persisted to disk for offline scenarios or to ensure no events are lost between application restarts. Please note that this adds a bit of overhead as events need to be serialized to disk on submission.

#### Configuration File
```xml
<!-- Use Folder Storage -->
<exceptionless apiKey="YOUR_API_KEY" storagePath="PATH OR FOLDER NAME" />
```
#### Code
```csharp
// Use folder storage
ExceptionlessClient.Default.Configuration.UseFolderStorage("PATH OR FOLDER NAME");
// Use isolated storage
ExceptionlessClient.Default.Configuration.UseIsolatedStorage();
```
***

### Disabling Exceptionless During Testing
You can disable Exceptionless from reporting events during testing using the `Enabled` setting.
#### Configuration File
```xml
<exceptionless apiKey="YOUR_API_KEY" enabled="false" />
```
#### Attribute
```csharp
using Exceptionless.Configuration;
[assembly: Exceptionless("YOUR_API_KEY", Enabled=false)]
```

***

### Custom Config Settings
Exceptionless allows you to add custom config values to your Exceptionless clients that can be set through the client config section, attributes or remotely on the project settings. These config values can be accessed and used within your app to control things like wether or not to send custom data with your reports. For example, you could have a `IncludeOrderData` flag in your config that you use to control wether or not you add a custom order object to your Exceptionless report data. You can even remotely turn the setting on or off from your project settings. Here is an example of doing that:
#### Configuration file
```csharp
<exceptionless apiKey="YOUR_API_KEY">
  <settings>
    <add name="IncludeOrderData" value="true" />
  </settings>
</exceptionless>
```
#### Attribute
```csharp
using Exceptionless.Configuration;
[assembly: ExceptionlessSetting("IncludeOrderData", "true")]
```
Then in your app, you can check the setting and determine if you should include the order data or not:
```csharp
using Exceptionless;

try {
  ...
} catch (Exception ex) {
  var report = ex.ToExceptionless();
  if (ExceptionlessClient.Default.Configuration.Settings["IncludeOrderData"] == "true")
      report.AddObject(order);
  report.Submit();
}
```

***

### Adding Static Extended Data Values with Every Report
You can have the Exceptionless client automatically add extended data values to every report that it submits like this:
#### Configuration file
```csharp
<exceptionless apiKey="YOUR_API_KEY">
    <data>
      <add name="Data1" value="Exceptionless"/>
      <add name="Data2" value="10"/>
      <add name="Data3" value="true"/>
      <add name="Data4" value="{ 'Property1': 'Exceptionless', 'Property2: 10, 'Property3': true }"/>
    </data>
</exceptionless>
```
#### Code
```csharp
using Exceptionless;
ExceptionlessClient.Default.Configuration.DefaultData["Data1"] = "Exceptionless";
```

***

### Adding Custom Tags with Every Report
You can have the Exceptionless client automatically add specific tags to every report that it submits like this:
#### Configuration File
```csharp
<exceptionless apiKey="YOUR_API_KEY" tags="Tag1,Tag2" />
```
#### Code
```csharp
using Exceptionless;
ExceptionlessClient.Default.Configuration.DefaultTags.Add("Tag1");
```

***

### Enabling Trace Message Collection
One config setting built into Exceptionless can be used to include the last X trace log messages with your event reports. You can enable this setting by specifying a `TraceLogLimit` setting with a value greater than 0. This value is the maxiumum number of trace messages that will be submitted with the event report.
#### Configuration File
```csharp
<exceptionless apiKey="YOUR_API_KEY">
  <settings>
    <add name="TraceLogLimit" value="10" />
  </settings>
</exceptionless>
```
#### Attribute
```csharp
using Exceptionless.Configuration;
[assembly: ExceptionlessSetting("TraceLogLimit", "10")]
```

***

### Self Hosted Options
The Exceptionless client can also be configured to send data to your self hosted instance. This is configured by setting the `serverUrl` setting to point to your Exceptionless instance. Please note that if you do not have SSL configured you must set the `enableSSL` setting to `false`.
#### Configuration file
```csharp
<exceptionless apiKey="YOUR_API_KEY" serverUrl="http://localhost" enableSSL="false" />
```
#### Attribute
```csharp
using Exceptionless.Configuration;
[assembly: Exceptionless("YOUR_API_KEY", ServerUrl = "http://localhost", EnableSSL = false)]
```