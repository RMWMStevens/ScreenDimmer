<img src=".github/images/logo.svg" alt="ScreenDimmer logo" width="96" height="96">

# ScreenDimmer

A small Windows tray app for people with more than one screen. Double-click it and every screen but the main one goes black, double-click again and they're back. The screens stay on, so your windows stay where they are.

<img src=".github/images/before-after.svg" alt="Two screens that are both on, and the same two screens with the second one black" width="960">

## Why I made it

For years I used DisplayFusion for only this. It can do much more, so I had to switch all of that off, on every PC and for every Windows user. In the end I wrote an app that does this one thing, and it uses about 3 MB of memory while it waits (measured on Windows 11 in December 2026).

I made it for my own use, but ideas are welcome as a pull request.

## Setup

There's no installer, just a zip:

1. Download it from the [releases page](https://github.com/RMWMStevens/ScreenDimmer/releases) and unzip it.
2. Run `ScreenDimmer.exe`. Its icon appears in the tray, next to the clock, although Windows may hide it behind the arrow there.

The app isn't signed, so Windows may show a warning the first time.

If you want it to start with Windows, press Win + R, type `shell:startup` and press Enter. Then put `ScreenDimmer.exe` in the folder that opens.

To get rid of it, exit the app and delete the file. That's all there is to it.

## Usage

- **Dim or undim:** double-click the tray icon, or press Ctrl and the decimal point of the number pad, with Num Lock on.
- **Exit:** right-click the tray icon and choose **Exit**.

## Good to know

- A screen you connect while the app runs doesn't get dimmed until you start the app again.
- The main screen always stays on, and you can't change the hotkey.
- It needs .NET Framework 4.7.2 or newer, but that's part of Windows 11, and of Windows 10 since version 1803.

## Build it yourself

Open `ScreenDimmer.sln` in Visual Studio with the .NET desktop development workload, and build it there, because `dotnet build` doesn't work for this project.
