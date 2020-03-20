## Tech Problem fixes:

React - If you are encountering an error that looks something like this:
1. npm ERR! code ELIFECYCLE 
1. npm ERR! errno 1 
1. npm ERR! my-app@0.1.0 start: `react-native-scripts start` 
1. npm ERR! Exit status 1 
1. npm ERR! Failed at the my-app@0.1.0 start script.

It could be that there is a problem with the project npm files. Best thing to do would would be to delete the '**node_modules**' file in your project directory and run the **npm install** command.