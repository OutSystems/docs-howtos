---
tags:
  - Android
  - Best Practices
  - Mobile app
  - Screens
  - Security
summary: Explore how to define mobile app deep links and Android Intents in OutSystems 11 (O11) for enhanced navigation and external interactions.
guid: cc1ae152-0388-4f6e-865c-323c88ea8c76
locale: en-us
app_type: mobile apps
platform-version: o11
figma:
audience:
  - Developer
outsystems-tools:
  - service studio
coverage-type:
  - apply
isautopublish: true
topic:
  - configure-android-deep-link-intents
  - configure-mobile-deep-links
---

# How to define Mobile App deep links

To define a deep link to a Screen (`<screen>`) of a Module (`<module>`) of a Mobile App use the following syntax:

    <app-identifier>://<module>/<screen>

Where `<app-identifier>` is the [App identifier you defined when generating your Mobile App Package](https://www.outsystems.com/tk/redirect?g=1aacc771-f914-4f95-889a-31f1dde06a38) in **lowercase**.

<div class="info" markdown="1">

As a best practice the App identifier of your Mobile App should be lowercase.
<br/>In deep links the `<app-identifier>` scheme must be lowercase, even if your App identifier has uppercase characters.
</div>

To include values for Input Parameters in your deep link use the following syntax:

    <app-identifier>://<module>/<screen>?<Parameter1>=<Value1>&<Parameter2>=<Value2>

<div class="info" markdown="1">

To open an external website from your mobile app, use the **OpenInExternalBrowser** client action from the [InAppBrowser Plugin](https://www.outsystems.com/forge/component-overview/1558/inappbrowser-plugin) with the **URL** set as the external website URL. The deep link back to the app works from the external browser.

In apps built with MABS 13 or later, the main WebView only loads pages from the app's own host. A **RedirectToURL** destination that points to an external website opens it in the device's default browser. In apps built with earlier MABS versions, the external website loads inside the WebView. On iOS devices, you can't call a deep link back to the app from it.

</div>

## Android intents

For Android end users with Chrome you can use [Android Intents](https://developer.chrome.com/docs/android/intents).
Android Intents allow the redirection of end users that do not have your App available on their device to your App page in the Google Play Store or to another URL specified by you.

<div class= "info" markdown= "1">

When you generate an Android App in OutSystems 10 it already includes a `BROWSABLE` Intent filter.
</div>

To define an Android Intent use the following syntax:

    intent://<module>/<screen>#Intent;scheme=<app-identifier>;package=<app-identifier>;end;

<div class="info" markdown="1">

The `scheme` parameter must be lowercase, even if your App identifier has uppercase characters. The `package` parameter should match your actual App identifier.
</div>

To specify a custom fallback URL (`<URL>`) add a string extra `S.browser_fallback_url=<URL>;` to the Intent:

    intent://<module>/<screen>#Intent;scheme=<app-identifier>;package=<app-identifier>;S.browser_fallback_url=<URL>;end;

## Additional considerations

* Don't pass critical information on the URL of deep links, as deep links aren't secure by design.

* The main use case of deep links in OutSystems apps is allowing navigation to specific parts of the target app.

* Ensure that actions available through deep links don’t risk users' data. For example, don’t allow other apps to directly delete content nor access sensitive information about users.
