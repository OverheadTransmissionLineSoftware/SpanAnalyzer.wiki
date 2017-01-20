## Download

Pre-built images are available on the following platforms:
* Linux (Ubuntu 16.04)
* Windows

## Dependencies
### Resource Files
SpanAnalyzer has resource (.xrc) files that must be present for the application to run. These include the forms and images that are loaded at runtime. These resources must be stored in the 'res' subdirectory of the application directory.

## Application Files

### Config
SpanAnalyzer configuration settings are stored in a single file in the application directory. This may not work well for a multi-user environment, but is the most simple method for now.

If this file is not present on startup, a new one will be created.

### Data
SpanAnalyzer stores data that is not document related and can be used whenever the application is running. The data file is in the application directory by default, but can be changed in the application config settings.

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