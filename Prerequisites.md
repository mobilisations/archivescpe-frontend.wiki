## Synopsis
Archvivescpe-frontend use classic javascript components arround angularJS.


###  you will need to install:
- NodeJS https://nodejs.org/en/docs/guides/
- npm but now, npm comes with node (package manager for javascript)
- bower: `npm install -g bower` (package manager for the project)
- protractor: `npm install -g protractor` (end to end testing)
- karma: `npm install -g karma` (javascript unit testing)
- nvm: `npm install -g nvm` (node version manager)

The recommanded approach seems to save all these packages into the project (--save-dev). I missed this part and read it after having installed all these package. Don't hesitate to do this and to propose it as a pull request.

###  bower components used: 
- angular, angular-loader, angular-mocks-angular-route
- bootstrap which should install jquery as a dependency. Thats also means we will need to migrate to bootstrap for angular (https://angular-ui.github.io/bootstrap/) to remove useless dependency on jquery
- bootstrap-css
- lodash
- restangular

