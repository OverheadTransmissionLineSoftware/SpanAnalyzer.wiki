## Download

Pre-built images will be made available in the future on the following platforms:
* Linux
* Windows

## Dependencies

### External Libraries
SpanAnalyzer will either be statically or dynamically to the wxWidgets libraries. If dynamically linked, the wxWidgets libraries will also have to be present on the system.

Other than wxWidgets libraries, there are no other library or package dependencies to mess up your system!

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