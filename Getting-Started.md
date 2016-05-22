## Dependencies

### wxWidgets Libraries
SpanAnalyzer can be statically or dynamically to the wxWidgets libraries. If dynamically linked, the wxWidgets libraries will also have to be present on the system.

### wxWidgets Forms
SpanAnalyzer has resource (.xrc) files that must be present for the application to run. These include the forms and images that are loaded at runtime. These resources must be stored in the 'res' subdirectory of the application directory.

## Files

### Config
SpanAnalyzer configuration settings are stored in a single file, which is stored in the application directory. This may not work well for a multi-user environment, but is the most simple method for now.

### Data
SpanAnalyzer stores data that is not document related and can be used whenever the application is running. The data file is in the application directory by default, but can be changed in the application config settings.