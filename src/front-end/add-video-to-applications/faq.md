---
tags:
  - Forge
  - Front-End
  - OutSystems UI
  - Traditional Web
  - UI
  - UI Patterns
  - Web
summary: Explore various methods to integrate videos into web applications using OutSystems 11 (O11) UI patterns and components.
guid: 3d01d650-6b50-4f86-a64a-09fc15bce11c
locale: en-us
app_type: traditional web apps, mobile apps, reactive web apps
platform-version: o11
figma: https://www.figma.com/file/kY6LwaHBP6HdTslYHlSadB/Front-End?node-id=147:325
audience:
  - Developer
  - Front-end developer
outsystems-tools:
  - service studio
  - forge
coverage-type:
  - apply
topic:
  - embed-streaming-video
  - use-video-pattern
isautopublish: true
---

# How to add video to your applications

This article describes how to add videos to your web applications using [OutSystems UI Patterns](https://outsystemsui.outsystems.com/OutSystemsUIWebsite/PatternOverview).

There are different ways to add videos to your OutSystems web applications:

* [By using a video file reached via URL](#add-video-files-to-your-app);
* [By using a local video file kept as a Resource](#add-video-files-to-your-app);
* [By streaming a video from YouTube, Vimeo, or other streaming platforms](#how-to-embed-video-streaming).
* [By using the YouTubeReactive component](https://www.outsystems.com/forge/component-overview/8604/youtubereactive) available in the [OutSystems Forge](https://www.outsystems.com/forge/) for (Reactive Web only).

## How to add video files to your web application {#add-video-files-to-your-app}

For the first two options, use the OutSystems UI Video Pattern where you can add the URL of a video file stored at a web server, or upload a video file to your OutSystems server and use it at a Resource. To learn about these two options refer to the [Video Pattern](https://success.outsystems.com/Documentation/11/Developing_an_Application/Design_UI/Patterns/Using_Web_Patterns/Controls/Video) documentation.

![Screenshot of the OutSystems UI Video Pattern interface.](images/video-ui-pattern.png "OutSystems UI Video Pattern")

## How to embed video streaming {#how-to-embed-video-streaming}

If you want to embed a video from a streaming platform like YouTube, Vimeo, or other streaming platforms, perform the following steps.

<div class="info" markdown="1">

In mobile apps built with MABS 13 or later, the main WebView only loads pages from the app's own host. On iOS, an iframe that points to a streaming platform stays blank unless you add the platform's host to `network.allowNavigation` in the extensibility configurations of the app. For example, use `"allowNavigation": ["https://player.vimeo.com/*", "https://player.example.com/*"]`. For more information, refer to [Allow navigation to other hosts](https://success.outsystems.com/Documentation/11/Delivering_Mobile_Apps/Customize_Your_Mobile_App/Configure_Accessible_Domains_for_Your_Mobile_App#allow-navigation).

</div>

1. Open the video you want to embed in your app in your Internet browser.

1. Use the Share option on the video and select the _Embed_ option.

1. Copy the source video path for embedding:

    ![Image showing the YouTube embed code dialog with the iframe code highlighted.](images/youtube-embed-code.png "YouTube Embed Code")

1. Write down the video _width_ and _height_ in case you want to use the default video size:

    ![Close-up of the YouTube embed code highlighting the width and height attributes.](images/youtube-embed-code-details.png "YouTube Embed Code Details")

1. In the Interface tab of Service Studio, drag the [Iframe](https://success.outsystems.com/Documentation/11/Developing_an_Application/Design_UI/Patterns/Using_Web_Patterns/Utilities/Iframe) block from the Toolbox into your application's screen.

1. At the Properties tab paste the embed URL into the SourceURL field.

    ![Screenshot of the OutSystems Service Studio interface showing where to paste the YouTube embed URL in the Iframe properties.](images/iframe-source-url.png "Iframe Source URL")

1. Type the video title. This field is optional.

1. Type the Height and Width values you wrote down to embed the video with its default size or use your own values. This field is optional.

Your video is now embedded in your application.
