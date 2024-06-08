# Prison Keys
A Pet Simulator 99 macro for Windows.

## Functionality
This macro uses prison keys to open the cells in the Prison Block.

### Features
- Unlocks cells and opens chests.
- Error handling for latency issues.
- Auto-reconnects.

# Installation

## AutoHotKey
Download AutoHotKey 2.0 from https://www.autohotkey.com/ and install it.

## Macro
1. Download the macro's zip file.
2. Unzip the downloaded file.
3. Remove the zip file after extraction.

# Requirements

## Computer Settings

| Setting | Requirement | How To Change |
| --- | --- | --- |
| Display Resolution | 1920x1080 | <kbd>Windows</kbd>+<kbd>I</kbd> > `Home` > `Display` |
| Scale | 100% | <kbd>Windows</kbd>+<kbd>I</kbd> > `Home` > `Display` |
| Keyboard | QWERTY | <kbd>Windows</kbd>+<kbd>I</kbd> > `Time & language` > `Language & region` |
| Language | English | <kbd>Windows</kbd>+<kbd>I</kbd> > `Time & language` > `Language & region` |

## Roblox Settings

| Setting | Requirement | How To Change |
| --- | --- | --- |
| Roblox Version | Web (not Microsoft Store) | https://www.roblox.com/ |
| Camera Mode | Classic | <kbd>Escape</kbd> > `Settings` |
| Movement Mode | Default | <kbd>Escape</kbd> > `Settings` |
| Action Mode | Priority | `Settings icon` > `Action Menu` |
| Vibrations | Off | `Settings icon` > `Action Menu` |
| Frame Rate | 60 (Recommended) | <kbd>Escape</kbd> > `Settings` |

## Pet Simulator 99

- Ensure zone 204 is unlocked.
- Standard Hoverboard (shiny hoverboards will disrupt the pathing).

# Using the Macro

## Loading the Macro
1. Navigate to the folder where you extracted the zip file.
2. Double-click the `ahk` file. This will initiate the macro and display the user interface.

## Regular Use
1. Load Pet Simulator 99.
2. Navigate to the last world.
3. Run the macro.

> [!NOTE]  
> Do not rotate the camera. It can be zoomed in and out but any rotation will cause any movement to certain areas to fail.

# Hot Keys
| Key | Function |
| --- | --- |
| <kbd>F5</kbd> | Exit the macro. |
| <kbd>F8</kbd> | Pause the macro. |

> [!NOTE]  
>  These shortcuts are configurable in the `Settings.ini` file.

# User Interface

| Control | Type | Description |
| --- | --- | --- |
| Zone | Listview Column | The zone the player is in |
| Action | Listview Column | The current action being performed by the player |
| Prison | Listview Column | The number of prison keys used |
| Golden | Listview Column | The number of golden keys used |
| Total | Listview Column | The total number of keys used |
| Pause | Button | Pauses the macro |
| Wiki | Button | Opens this wiki |
| Reconnect | Button | Reconnects to the server |

# User Configuration

## Basic Configuration
Basic configuration is completed in the `Settings.ini` file. Any changes made to this file take effect immediately.

## Advanced Configuration
Advanced configuration is completed using the following `ahk` files. The macro must be restarted for any of these changes to take effect.
| File | Description |
| --- | --- |
| `Lib\Movement.ahk` | Contains paths to different cells |
| `Lib\Coords.ahk` | Contains coordinate locations for PS99 controls |