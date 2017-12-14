# Style Guide

## App Variables
There is a file called _app_variables.scss where we can store common values such as font sizes, colors, box-shadows, and other common css values across the app. Create a variable beginning with the '$' character and a unique name, and then assign it the desired value. The _app_variables.scss file is included in the app.scss file, so the variables can be used in any other files imported after _app_variables.scss in this file.

## MDL classes for routes
Every template file in the app has an mdl-route__route-name class in the body tag. Create a new file to contain all of the style elements for a particular route and begin each file with a selector for that mdl-route classname associated with that file. All styles for this page should be contained in that selector.