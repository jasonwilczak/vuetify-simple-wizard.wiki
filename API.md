# Component Properties
## Developer
* Description
  * Use to enable developer specific features
* Required: false
* Valid Setup:
  * `<vuetify-simple-wizard :developer="{'verboseLogging':'true','logger':myLogger}">`
### verboseLogging
* Description
  * This option is used to flag whether the internal component should write out logging from various steps and events 
* Required: false
* Valid setup: 
  * `:developer="{'verboseLogging':'true'}"`
* Acceptable Values
  * 'true' or 'false'
* Default
  * Will default to 'false' if not set
### logger
* Description
  * This option will take in a user defined method for logging
* Required: false
* Valid setup:
  * `:developer="{'verboseLogging':'true', 'logger':myLogFunction}"`
  * Note that 'verboseLogging' must be true for you to receive logs
* Acceptable Values
  * Any function defined in the available methods section
  * Your function structure must accept one argument which will have the log message from the component
* Default
  * Will use console.log if verboseLogging is true and no logger function is specified
# Component Methods