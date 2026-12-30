---
tags:
  - Cordova
  - iOS
  - Libraries
  - Mobile app
  - Native App
  - Plugins
summary: OutSystems 11 (O11) supports CocoaPods for integrating Objective-C Cordova plugins, simplifying dependency management in iOS app development.
guid: def5c0a7-de9e-4c33-b0ef-514b7339a025
locale: en-us
app_type: traditional web apps, mobile apps, reactive web apps
platform-version: o11
figma: https://www.figma.com/file/gKoXqtZTY2IJjyMWschrRB/Integrations?type=design&node-id=1242%3A283&mode=design&t=KeqXSCveJy9c8SEG-1
audience:
  - Developer
  - Front-end developer
outsystems-tools:
  - service studio
coverage-type:
  - apply
topic:
  - check-plugin-uses-cocoapods
  - cocoapods-support-outsystems
isautopublish: true
---

# Does OutSystems support CocoaPods

Yes, OutSystems currently provides support for CocoaPods-dependent plugins that are built using Objective-C.

<div class="info" markdown="1">

MABS 13 supports Swift Package Manager (SPM) for iOS dependencies, and Capacitor apps use SPM by default instead of CocoaPods. CocoaPods trunk is read-only since 2 December 2026. In MABS 13 and later, the `iosPackageManager` build configuration selects the package manager of a Capacitor app, and MABS ignores the `spmPreview` build configuration. For more information, refer to the [breaking changes](https://success.outsystems.com/support/release_notes/mobile_apps_build_service_versions/mabs_13_release_notes/#breaking-changes) in the MABS 13 release notes. The guidance in this article still applies to apps built with earlier MABS versions.

</div>

## What is CocoaPods?

CocoaPods is a dependency manager for Swift and Objective-C Cocoa projects that includes over 36 thousand libraries and is used by more than 2 million apps.

Since OutSystems 10, this feature allows to integrate with even more Cordova plugins with third-party libraries and frameworks dependencies for iOS platforms. This means OutSystems developers have a larger set of Cordova plugins available to use in their applications.

By using CocoaPods, developers can save a lot of tedious work when using Cordova plugins. Let's use [phonegap-plugin-push](https://github.com/phonegap/phonegap-plugin-push "https://github.com/phonegap/phonegap-plugin-push") as an example. Previously, in order to use it, you had to add all the dependencies by hand in your plugins.xml file. Next, you needed to get the source code for each of the dependencies and build the code for each dependency targeting every supported architecture. This was both time-consuming and error-prone.

Now, with CocoaPods support, developers only need to include the phonegap- plugin-push plugin in their application, and OutSystems takes care of all the dependencies work for you.

Note that, for now, OutSystems only supports Objective-C Cocoa projects.

## How to know if your plugin uses CocoaPods?

If you're curious and want to know if your plugin uses CocoaPods, follow the steps described below:

1. In your environment, open your plugin module.

1. Click the plugin module and open the extensibility configurations.

    ![Screenshot of the OutSystems plugin module interface highlighting the extensibility configurations option.](images/cocoa-1-ss.png "OutSystems Plugin Module Interface")

    ![Close-up of the OutSystems interface showing an arrow pointing to the extensibility configurations option.](images/cocoa-2-ss.png "OutSystems Extensibility Configurations Arrow")

1. Here you will find a JSON with the URL or the identifier for your plugin location.

    ![Popup window displaying a JSON configuration for a plugin with a URL link in OutSystems.](images/plugin-extensibility-configurations-popup-ss.png "Plugin Extensibility Configurations JSON Popup")

1. Open this URL in the browser and search for a plugin.xml file (check [this example](https://github.com/phonegap/phonegap-plugin-push/blob/master/plugin.xml "https://github.com/phonegap/phonegap-plugin-push/blob/master/plugin.xml")).

    ![List of files in a GitHub repository with the plugin.xml file highlighted.](images/github-plugin-xml-file.png "GitHub Repository File List")

1. Open the plugin.xml file and search for podspec framework (check [this example](https://github.com/phonegap/phonegap-plugin-push/blob/v2.0.0/plugin.xml#L87 "https://github.com/phonegap/phonegap-plugin-push/blob/v2.0.0/plugin.xml#L87")).

<div class="info" markdown="1">

To generate the app successfully, make sure that the podspec framework version is correct in the plugin.xml.

For MABS 13, also check that the plugin.xml declares a `cordova-ios` engine of version 8 or higher. MABS 13 doesn't add plugins that declare a lower version to the iOS app, and the build doesn't show an error. For more information, refer to the [breaking changes](https://success.outsystems.com/support/release_notes/mobile_apps_build_service_versions/mabs_13_release_notes/#breaking-changes) in the MABS 13 release notes.

</div>
