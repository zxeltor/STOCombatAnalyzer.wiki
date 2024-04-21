# Revision History
- 1.0.0-beta.1: Made a few changes to the Settings tab. Added a description for each setting, and modified the STO folder detection logic.
- 1.0.0-beta.2: Did a cleanup. Have a new click-once publish option for the project. Deployed installer.
- 1.0.0.13-beta.2: Fixed a bug with the Combat End time logic. Updated logic a bit with Combat start and end to improve performance.
- 1.0.2.0-alpha: Added a new config parameter: HowLongBeforeNewCombat (How long to wait in seconds between attacks before an event is considered part of a new combat instance.) Also switched application to alpha, since I'm still doing development.


# Installer
I've been working on a ClickOnce installer for the application. 

If you're interested, you can install it from here. [Installer](https://starfleet.engineer/StoCombatAnalyzer/Installer/StoCombatAnalyzer.application)

If you don't have the pre-requisites installed, or you're not sure, you can try this installer. [Setup](https://starfleet.engineer/StoCombatAnalyzer/Installer/setup.exe)

## Pre-Requisites
.NET 8 runtime

I've been working on a ClickOnce installer for the application.



# Future Endeavors
1. Work on a GitHub workflow to build the application.
2. Figure out the nuances of the STO combat logs, so I can include more/correct statistics in the APP.
3. When I'm more comfortable with the STO logs, work on a real-time analyzer component.
