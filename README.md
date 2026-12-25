<img src=".github/images/logo.svg" alt="ScreenDimmer logo" width="96" height="96">

# ScreenDimmer

A small Windows tray app for people with more than one screen. One double-click turns every screen but the main one black, and another one brings them back. The screens stay on, so your windows stay where they are.

<img src=".github/images/before-after.svg" alt="Two screens that are both on, and the same two screens with the second one black" width="960">

## Setup

There is no installer.

1. Download the zip from the [releases page](https://github.com/RMWMStevens/ScreenDimmer/releases) and unzip it.
2. Run `ScreenDimmer.exe`. Its icon appears in the tray, next to the clock. Windows may hide it behind the arrow there.

The app is not signed, so Windows may show a warning the first time.

To start it with Windows, press Win + R, type `shell:startup` and press Enter. Then put `ScreenDimmer.exe` in the folder that opens.

To remove it, exit the app and delete the file.

## Usage

- **Dim or undim:** double-click the tray icon, or press Ctrl and the decimal point of the number pad, with Num Lock on.
- **Exit:** right-click the tray icon and choose **Exit**.

## Good to know

- In release v1.0.0-alpha, **Exit** gives an error when you have not opened **Settings** since the app started. Open **Settings** once, then choose **Exit**.
- A screen you connect while the app runs is not dimmed until you start the app again.
- The main screen always stays on, and the hotkey cannot be changed.
- It needs .NET Framework 4.7.2 or newer, which is part of Windows 11, and of Windows 10 since version 1803.

## Why I made it

For years I used DisplayFusion for only this. It can do much more, and I had to switch all of that off, on every PC and for every Windows user. So I wrote an app that does this one thing. It uses about 3 MB of memory while it waits (measured on Windows 11 in December 2026).

I made it for my own use, but ideas are welcome as a pull request.

## Build it yourself

Open `ScreenDimmer.sln` in Visual Studio with the .NET desktop development workload, and build it. `dotnet build` does not work for this project.
