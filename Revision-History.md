| Date | Version | Description |
| ------- | ------- | ------- |
| 2024-06-24 | 1.1.0 | Added the map detection feature. |
| 2024-06-25 | 1.1.1 | Fixed [Issue 1](https://github.com/zxeltor/STOCombatAnalyzer/issues/1). A couple other minor changes. |
| 2024-06-26 | 1.1.2 | Made some enhancements to the map detection logic. |
| 2024-07-02 | 1.3.0 | Made changes to map detection logic. Added map detection settings editor tab. |
| 2024-07-04 | 1.3.1 | Made some quality of life improvements. Mostly for the detections settings tab. |
| 2024-07-10 | 1.4.0 | Added a new search box to the data grid section of the UI. |
| 2024-07-28 | 1.5.0 | Added a new option in settings. You can choose to combine pet entities in the UI, so it combines pet data by display label, instead of display each by unique id. Also added a pretty new icon. |
| 2024-08-11 | 1.6.0 | Modified current combat entity metrics, and added several more. Current metrics (Damage, DPS, Max Hit, Hull Damage, Shield Damage, Attacks, Crit %, Flank %, Kills, Heals, and HPS). |
| 2024-08-11 | 1.6.1 | Did a little cleanup, and some restyling for the combat entity tree view control.|
| 2024-08-13 | 1.7.0 | Reorganized the UI a bit to improve workflow and layout. Added a couple parameters to support the layout changes. |
| 2024-08-14 | 1.8.0 | Added a feature to event type breakdown section. You can now pick which metric to display in the bar chart. |
| 2024-08-16 | 1.9.0 | Add a new configurable feature to detect player inactive timespans, and apply them to DPS and HPS metrics. |
| 2024-08-17 | 1.9.1 | Fixing a bug introduced in the last release. Had a use case where DPS and HPS calculations were coming back negative. |
| 2024-08-17 | 1.10.0 | I was bored, so I added a new feature to download and install the latest official MapDetectionSettings JSON. |
| 2024-08-21 | 1.11.0 | * Updated to  new release 1.11.0
* Forgot to update the version of the new JSON map detect settings
* Updated the app default map settings to the latest version
* Increased the length scale for the main combat select combo box.
* Another screenshot update for the Detection settings editor.
* Added logic to fix the plot of the InActive rectangles on the scatter plot. The rectangle height was based on the min and max values of an event type. If the event type did zero damage, the InActive rectengles wouldn't be visible.
* Updated a few screen shots for recent changes to the UI
* Found some issues with the parsing of internal ids. Extra spaces in player names was causing an issue. I switched to using compiled regex objects to parse player and non-player internal ids.
* Made some minor UI changes. Added a enable checkbox for the scatter plot to display player inactive timespans. Added a couple conifg items to main settings.
* Made changes to the logic enabling/disabling the Non-Player entites display in the UI. Also switched the Player and Non-Player controls from listview to datagrid.
* Updated to the latest version of scott plot. Had to make a couple code changes to accomodate this.
* Moved the about tab into it's own control
* Did a rework of the map settings tab. I moved the contents into it's own control, modified the layout, and added some new tools to assist in editing combat map entities.
* Found various issues in combat log file parsing. While working on a rework of the map detection logic, I found cases where fields in the log will occasionally have special characters like tabs and line feeds. Also found a couple other logic errors unrealted to the parsing,
* Made changes to input dialog, so special characters are stripped from the text field, before the result is saved in the app.
* Made some changes to support new logic in map detection.
* Added optional parameter to deserialization methods to remove special characters. The default is true.
* Added string extension method to remove special characters \t\v\r\n.
