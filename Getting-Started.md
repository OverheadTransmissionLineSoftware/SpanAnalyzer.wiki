## Download

Pre-built images are available on the following platforms:
* Linux (Ubuntu 16.04)
* Windows

## Application Files

### Config
SpanAnalyzer configuration settings are stored in a file. The defaults are:
  - Linux: `/home/$USER/.config/OTLS/SpanAnalyzer/spananalyzer.conf`
  - Windows: `%AppData%\OTLS\SpanAnalyzer\spananalyzer.conf`

If this file is not present on startup, a new one will be created.

### Data
SpanAnalyzer stores data that is not document related and can be used whenever the application is running. The data file is in the default user location, but can be changed in the application config settings.
  - Linux: `/home/$USER/.config/OTLS/SpanAnalyzer/appdata.xml`
  - Windows: `%AppData%\OTLS\SpanAnalyzer\appdata.xml`

If this file is not present on startup, a new one will be created.

### Documents
Like many other applications - SpanAnalyzer has it's own document file type. This allows the user to create/save document files for the many span analysis projects they work on.

## Example
An example is included in the [releases](https://github.com/OverheadTransmissionLineSoftware/SpanAnalyzer/releases).

* Start the application
* Add a cable
  * Select from the menu `Edit -> Cables`
  * Add the `ACSR_Drake.cable` file located in the `test/cables` directory
  * Select `Ok`
* Open the example document file
  * Select from the menu `File -> Open`
  * Select the `test.spananalyzer` file located in the `test` directory
* Activate a span for analysis
  * Double click an entry in the `Edit Pane`
* Select a result to view
  * From the `Results Pane`, select the `Stringing` filter
  * Select an entry to view plot(s)

If the above steps aren't working, it might be helpful to check the logs. Select from the menu `View -> Logs`.