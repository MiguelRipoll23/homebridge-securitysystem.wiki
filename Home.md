Welcome to the homebridge-securitysystem Wiki!  homebridge-securitysystem is a fully-featured security system for HomeKit, with many configurable options for all of your security needs.

<img align="left" width="123" height="285" alt="Modes" src="https://github.com/user-attachments/assets/71b483ed-3de4-409e-af02-da0e8b57138f">
This plugin exposes four possible security modes: <code>Home</code>, <code>Away</code>, <code>Night</code>, and <code>Off</code>.  There is no inherent difference between the three armed modes <code>Home</code>, <code>Away</code>, and <code>Night</code>; they are simply three different security scenarios that are customizable, presumably so they behave differently when, for example, you are at home, away, or asleep.  These modes are activated by the user within the Home app, and may also be activated using automations.  HomeKit often requires confirmations when automatically changing modes, so these confirmations can be bypassed using mode switches (see the <a href="#Switches">Switches</a> section).  If there are any arming modes you don't want to use, you may disable them within the plugin configuration in HomeBridge.
<br /><br />
The system can then be in any of five states: <i>Disarmed</i>, <i>Armed Home</i>, <i>Armed Away</i>, <i>Armed Night</i>, or <i>Triggered</i>. You will need to create your own automations in HomeKit to trip the security system, and you will need to create your own automations to perform any actions (such as sounding/silencing a siren) when the system triggers/resets (the system will reset after being triggered if the mode is changed to any other mode or to <code>Off</code>).
<p align="center">
    <img alt="Disarmed State" align="top" height="80" src="https://github.com/user-attachments/assets/8dfce15f-1842-46b3-9195-9d6208b8a7a1">
    <img alt="Home State" align="top" height="80" src="https://github.com/user-attachments/assets/3ad8c471-787a-44aa-a0e3-2f0dd195cd87">
    <img alt="Away State" align="top" height="80" src="https://github.com/user-attachments/assets/36474687-f31b-4624-b213-6291dceb77f6">
    <img alt="Night State" align="top" height="80" src="https://github.com/user-attachments/assets/fba6420f-7f37-42bb-933c-02023c0e8664">
    <img alt="Triggered State" align="top" height="80" src="https://github.com/user-attachments/assets/fba21439-d76d-4b08-855e-653df3861599">
</p>
<br clear="left" />

# Configuring the Security System in HomeBridge

## Switches
### Mode-Related Switches
* __Mode Switches__ - Designated switches for each mode (<code>Home</code>, <code>Away</code>, <code>Night</code>, and <code>Off</code>) that allow you to activate or observe the status of a particular mode.  These are "set-only" switches, meaning trying to turn them off does nothing.  While it is possible to use automations to directly change the active mode in HomeKit (e.g. when you leave or arrive home), HomeKit requires user confirmation for these automatic changes.  Using the mode switches bypasses these user confirmations.  The mode switches also follow the active state regardless of how it is set, so they can be used as conditions in automations.
* __Extended Away__ - This switch is similar to the standard away-mode switch except that it will not automatically turn on if <code>Away</code> mode is activated in any other way.  This is useful, for example, if you want to enable special automations only for extended time away such as vacation.
* __Pause Mode__ - Temporarily disarms the security system by setting the active mode to <code>Off</code>.  When the Pause Mode switch is turned off again, the active mode returns to its previous state.  The Pause Mode timer, if set to any value other than 0, will automatically turn off Pause Mode after the set time, re-arming the system.
* __Global Arming Lock__ - Prevents a disarmed system from being armed.  If the active mode is <code>Off</code> and the Arming Lock is turned on, activating any other mode will still leave the system in a <i>Disarmed</i> state.  A few scenarios to note: if the Arming Lock is turned on while the system is already armed, the system will remain armed.  Furthermore, if an arming mode is activated while the Arming Lock is on, that mode will not arm the system, and the system will remain disarmed even after the Arming Lock is turned off.  Be sure to watch the security status icon to verify whether the system is armed or not.
* __Per-Mode Arming Locks__ - These switches function in the same way as the global Arming Lock, but will only prevent their respective mode from arming the system.  One extra scenario to note with these switches: if the system is armed and you switch to a different arming mode whose arming lock is on, the active mode will change, but the <i>state</i> of the system will settle on the last unlocked mode selection you were at or passed through.  For example, if the active mode is <code>Home</code> and the Arming Lock Night switch is on, activating the <code>Night</code> mode will hold, but since you passed through <code>Away</code> on the way to selecting <code>Night</code>, the <i>state</i> of the system will change to <i>Armed Away</i>.  The Arming Lock switches are still experimental and may change in the future.

### Trip-Related Switches
* __Global Trip__ - This will trip the security system if any mode other than <code>Off</code> is active.  Turning this switch off will disarm the system by setting the active mode to <code>Off</code>.
* __Trip Override__ - This is similar to Global Trip, but it will immediately and unconditionally trigger the security system, even if the system is disarmed.  This is useful for an SOS/Panic switch.
* __Per-Mode Trip Switches__ - These switches function in the same way as the Global Trip except that they will only trip or reset the system if their respective mode is active.
* __Additional Trip Switches__ - These are extra per-mode Trip switches that function exactly the same as the others, and allow you to configure countless trip and response automation scenarios.

### Other Switches
* __Audio Enable__ - This is a global switch to enable or disable audio (except for alarm triggered).

## Sensors
Unlike switches, sensors can be used to get notifications on your phone by enabling notifications in the Home app.  The trip/trigger sensors can be set to assert repeatedly to make sure you don't miss them.
* __Arming Sensor__ - This sensor will assert when the system is armed.
* __Tripped Sensor__ - This sensor will assert when a Trip switch is on, and pulse at the set rate.  If the pulse rate is set to 0, it will assert steady on.
* __Triggered Sensor__ - This sensor will assert when the system is triggered, and pulse at the set rate.  If the pulse rate is set to 0, it will assert steady on.
* __Triggered Reset Sensor__ - This sensor will assert when the system is reset after having been triggered.

## Audio
If you have speakers connected to your HomeBridge server and ffmpeg installed<sup>1</sup>, you can play event-based sounds by placing whichever appropriately-named sound files you want in the specified folder's applicable language folder (e.g. en-US).  By default, this folder is located at <code>/var/lib/homebridge/node_modules/homebridge-securitysystem/sounds/\<specified language\>/</code>, but you can specify any folder and language subfolder you want using the plugin config.  The following named sound files may be added:
* target-home.mp3
* target-away.mp3
* target-night.mp3
* current-home.mp3
* current-away.mp3
* current-night.mp3
* current-off.mp3
* current-warning.mp3
* current-triggered.mp3

<sup>1</sup>Configuring speakers and ffmpeg is beyond the scope of this document.

## Remote Access Web Interface
The plugin provides a server and API for other services to interact with and control your security system over a web interface.  When configuring the server in the plugin config, you will need to choose a custom port (remember port 80 is already in use by the HomeBridge web interface) and an API key.  You can view information about the server and API using a web browser on your local network: http://\<HomeBridge server IP address\>:\<port number\> (e.g. http://192.168.1.123:8080).

## Webhooks
Web hooks allow you to notify other devices or services of security system events.  Specify the address of the other device/service, and configure it to listen for the relevant calls which you can set up in the plugin config.

## Shell Command Execution
The plugin allows you to execute event-based shell commands on your HomeBridge server for different security system events.  You can set these up in the plugin config.

## MQTT
The plugin allows you to publish which of the five states your security system is in to an MQTT broker, which you can set up in the plugin config.