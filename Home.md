Welcome to the homebridge-securitysystem wiki!

## Frequently Asked Questions

### What do `Siren Away`, `Siren Home`, `Siren Night` switches do?

They trigger the security system if their mode is selected, otherwise they will fail.

### Why not just one single `Siren` switch?

You can disable the `Show Siren Mode Switches` option under the switches section from the plugin settings and enable the global `Siren` switch with the option `Show Siren Switch`. This will require you to add a condition to the automation using a advanced HomeKit app like Eve to check the current mode in order to trigger depending on the current selected mode.

### I have some contact sensors. How do I use that to trigger the alarm?

Create an automation that turns on the `Siren` switch.

### I have some motion sensors. How do I use them to trigger the alarm?

Same answer as the previous question :)

### How do I get the alarm to be set automatically when the last person leaves home?

Enable the `Show mode switches` option under the switches section from the plugin settings and create an automation turns on the `Mode Away` switch when last person leaves the house (this will bypass the HomeKit confirmation from iOS).

### How do I get the alarm to be turned off when the first person arrives home?

Enable the `Show mode switches` option under the switches section from the plugin settings and create an automation turns on the `Mode Off` switch when the first person arrives home (this will bypass the HomeKit confirmation from iOS).