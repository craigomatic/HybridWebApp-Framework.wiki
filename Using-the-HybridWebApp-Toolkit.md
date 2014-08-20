For convenience, the HybridWebApp Toolkit provides a reusable control that can be dropped into a new project in Visual Studio.

To install using NuGet: [Install-Package HybridWebApp.Toolkit](https://www.nuget.org/packages/HybridWebApp.Toolkit/)

Then add a reference to `xmlns:toolkit="using:HybridWebApp.Toolkit.Controls"` and the HybridWebView control in your XAML:
```xml
<Page
    x:Class="MyHybridWebApp.MainPage"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:local="using:MyHybridWebApp"
    xmlns:toolkit="using:HybridWebApp.Toolkit.Controls"
    xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
    mc:Ignorable="d">

    <Grid Background="{ThemeResource ApplicationPageBackgroundThemeBrush}">
        <toolkit:HybridWebView WebUri="http://craigomatic.github.io/HybridWebApp-Framework" MessageReceived="HybridWebView_MessageReceived" CssResourcePath="ms-appx:///www/css/app.css" JsResourcePath="ms-appx:///www/js/app.js" />
    </Grid>
</Page>
```
Handling the MessageReceived event off the HybridWebView control is important as this is where the messages from the website back to the host app will land:

```csharp
private async void WebHost_MessageReceived(HybridWebView sender, ScriptMessage msg)
{
    switch (msg.Type)
    {
        case "myCustomMessageType":
            {
                var myCustomObject = JsonConvert.DeserializeObject<MyCustomObject>(msg.Payload);
                break;
            }
    }
}
```

## See Also
[[HybridWebView Control]]