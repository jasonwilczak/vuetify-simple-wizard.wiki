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
## onNext
* Description
  * This allows you to hook into the next button click event
* Required: false
* Valid Setup:
  * `:onNext="myNextClickedFunction"`
* Acceptable Values
  * Any function defined in the available methods section
  * Your function structure should accept one parameter which identifies the current page value
  * Your function needs to return true if the user can continue, or false if not
* Default
  * Will automatically move the user to the next step
## onBack
* Description
  * This allows you to hook into the back button click event
* Required: false
* Valid Setup:
  * `:onBack="myBackClickedFunction"`
* Acceptable Values
  * Any function defined in the available methods section
  * Your function structure should accept one parameter which identifies the current page value
  * Your function needs to return true if the user can continue, or false if not
* Default
  * Will automatically move the user to the previous step
## steps
* Description
  * This holds the information about each step in the wizard
* Required: true
* Valid Setup:
  * `:steps="mySteps"`
* Acceptable Values
  * An array of objects:  `mySteps: [{label,slot,options:{previousStepLabel,nextStepLabel},nonLinear,validate}]`
## scrollToTopOnStepChange
* Description
  * This is 'true' by default and will make your wizard scroll to the top when the step is changed
* Required: false
* Valid Setup:
  * `:scrollToTopOnStepChange="false"`
* Acceptable Values
  * Boolean: true OR false
# Component Methods