# HybridWebView Control

The HybridWebView Control is part of the HybridWebApp.Toolkit project (or [NuGet package](https://www.nuget.org/packages/HybridWebApp.Toolkit/)) and is a simple way to begin integrating the HybridWebApp Framework into new projects.

## Installation

Add the package to a new Windows Phone 8, Windows Phone 8.1 or both the Phone and Windows projects within a Universal App project via NuGet.

This can be done via the Package Manager Console using the command:

[Install-Package HybridWebApp.Toolkit](https://www.nuget.org/packages/HybridWebApp.Toolkit/)

## Usage

Open up the XAML for the page that will host the control. Usually this will be something like MainPage.xaml and add a reference to `xmlns:toolkit="using:HybridWebApp.Toolkit.Controls"` and the HybridWebView control in your XAML:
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
        <toolkit:HybridWebView />
    </Grid>
</Page>
```
Next, enter the **resolved** starting page for the website you want to manage. If you enter a URI that redirects, ie: http://example.org which resolves/redirects to http://www.example.org the framework will not function as expected and you'll enter into a world of pain.

```xml
<toolkit:HybridWebView WebUri="http://www.example.org" />
```

At this point you'll now have an app that loads the specified website on load which isn't very interesting.

Next, lets start customising the look and behaviour of this website by adding js and css to the project and instructing the HybridWebView control to load them.

This is as simple as creating two files within the project (lets call them app.js and app.css) and referencing them from the control:

```xml
<toolkit:HybridWebView CssResourcePath="ms-appx:///www/css/app.css" JsResourcePath="ms-appx:///www/js/app.js" />
```
Styles added in the css file will be applied and JavaScript will be injected into the page when the website finishes loading.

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

## HybridWebView Members

**LoadingBackgroundBrush**

The brush used on the loading overlay

**LoadingBackgroundImage**

The image displayed on the loading overlay

**LoadingBackgroundImageWidth**

Width of the image displayed on the loading overlay

**OfflineBackgroundBrush**

Brush used on the offline overlay

**OfflineBackgroundImage**

Image displayed on the offline overlay

**OfflineBackgroundImageWidth**

Width of the image displayed on the offline overlay

**CssResourcePath**

Path to the CSS resource file, ie: ms-appx:///www/css/app.css

**CssResourcePathPhone**

Path to additional CSS that should be loaded for the phone, ie: ms-appx:///www/css/app.phone.css

**CssResourcePathNotPhone**

Path to additional CSS that should be loaded for the phone, ie: ms-appx:///www/css/app.notphone.css

**JsResourcePath**

Path to the JS resource file, ie: ms-appx:///www/css/app.js

**WebUri**

The URI that should be loaded by the control. Very important to specify the correctly resolved initial URI here.

**NavigateOnLoad**

When true, the navigation will begin when the control loads

**EnableLoadingOverlay**

When true, the default loading overlay is displayed during navigation requests. 

**EnableOfflineOverlay**

When true, the default offline overlay is displayed when navigation attempts fail due to connectivity

**OpenOtherHostsExternal**

When true, all requests do a host/path combination that differs from the WebUri will be opened in an external IE window

**WebRoute**

Used to specify custom routing rules

**CanGoBack**

When true, the control can navigate backward

**CanGoForward**

When true, the control can navigate forward