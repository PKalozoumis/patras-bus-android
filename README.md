# 🚌 Patras Bus (Android App)

This Android app uses the REST API provided by https://patra.citybus.gr/el/stops to estimate when buses will arrive at a particular stop in Patras, Greece. It was created purely for personal use between 2024 and 2025 to aid with my transportation as a student on Patras's 601 and 609 lines which go to the University and city center respectivelty. It acts as a replacement to the official bus stop site which was (and still is) extremely show and hard to navigate, as it loads too many irrelevant lines at once.

> [!NOTE]
> This app was originally a [Python script](https://github.com/PKalozoumis/patras-bus-CLI) that can run on your phone through Termux. For further details on how we get the data, refer to that repository's README

# Features
- An Android app written in **Kotlin** using **Jetpack Compose**

- Up-to-date stop data pulled directly from the official REST API using **Retrofit**. Simply press the "Refresh" button to send a request.

- Support for **two lines**: 601 and 609

- See every bus (from the supported lines) that arrives at a particular stop within the next **30 minutes**. Multiple buses may be approaching the same stop during that time frame.

- An **interactive map** using the free [Google Maps SDK for Android](https://developers.google.com/maps/documentation/android-sdk/start), where you can pick any stop you want. Red pins are for line 601, whereas blue pins are for 609. Purple means that both lines go through that stop.

- Add a stop to your **favorites list** for easier access!

- Stop locations are **cached** for quicker and even offline access. They still update occasionally in case the stops change location (has happened...)

> [!WARNING] 
> This app was designed for personal use. Thus, it only supports as much functionality as I needed and no more. The two supported lines are hard-coded. It also doesn't work well on varying screen sizes

# Screenshots

> [!NOTE]
> The following screenshots were taken using Android Studio's emulator, on a `Pixel_7_Pro_API_34` virtual device (AVD)

### Main Screen
See when a bus arrives at each line

<p align="center">
    <img src="README_ASSETS/Screenshot_1.png" alt="" width="30%">
</p>

### Map Screen
Choose any stop you want. Red pins are for 601, blue pins are for 609 and purple are for both

<p align="center">
    <img src="README_ASSETS/Screenshot_2.png" alt="" width="30%">
</p>

### Favorite Stops
Tap on the heart icon to add a stop to your favorites for easier access

<p align="center">
    <img src="README_ASSETS/Screenshot_3.png" alt="" width="30%">
</p>


# How to Run

First, clone this repository and enter the directory:
```shell
git clone git@github.com:PKalozoumis/patras-bus-android.git

cd patras-bus-android
```

The easiest way to build the app is through Android Studio. Just open the repository folder in it. This process will give you an APK file that you can install on your phone, assuming you allow external sources for install.

### Getting an API key
To use the map features, you need a Google Maps API key. Note that using this 
API for Android apps is 100% free. There are comprehensive instructions in the [official setup page](https://developers.google.com/maps/documentation/android-sdk/get-api-key). The steps go roughly like so:

  - Create a Google Cloud account from your main Google account
  - Create a new project
  - Go to the billing page and link the project to a billing account. Create a billing account, if needed
  - Enable the Google Maps SDK
  - Go to the Keys & Credentials page to get the API key

Once you have the key, rename the `secrets.properties.example` file into simply `secrets.properties` and replace the existing "API key" inside...

> [!TIP]
> You can skip this step and the app will work, but the map will not render. Pins will still work, but usability will suffer greatly

# License
▶ Icons designed by [OpenMoji](https://openmoji.org/) – the open-source emoji and icon project. License: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/#).

[Oncoming Bus](https://openmoji.org/library/emoji-1F68D/) icon was adapted by me to change its color from yellow to blue, and is freely available to use under the same license.