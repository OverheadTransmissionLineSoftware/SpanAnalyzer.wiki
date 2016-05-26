This is GitHub, so the invitation is always open to those who want to get involved!

## Build Tools
The official build system is [Code::Blocks](http://codeblocks.org/). It's a cross-platform IDE that does basically everything. That being said, future efforts will be made to support Visual Studio 2013 Community Edition to cater to Windows developers.

* IDE (Code::Blocks or Visual Studio 2013)
* Git

## Build Setup
See the README file in the build subdirectory for details.

## Documentation
All of the source code is documented using [Doxygen](http://doxygen.org). HTML pages can be generated to help view the code (classes, structs, functions, header files, etc) rather than traversing each individual source file.

Future efforts will be made to host the code documentation on a website, but for now local web pages can be generated using the doxygen config file in the docs subfolder. After running Doxygen, open the 'index.html' file in your browser and enjoy!

## Contributing Code
* Base from the 'develop' branch
* Markup and add code following the [Google C++ Style Guidelines](https://google.github.io/styleguide/cppguide.html)
* Document the code using Doxygen markup (documentation errors will be reported in a Doxygen log file when generating the web pages)
* Use *nix line endings for consistency
* Submit a pull request! Try to limit to one feature to compartmentalize and keep things easy to understand.
* Feel free to contact developer(s) with questions or remarks