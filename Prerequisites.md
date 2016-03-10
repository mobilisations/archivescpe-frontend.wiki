## Synopsis
Archvivescpe-frontend use classic javascript components arround angularJS.


###  you will need to install:
- NodeJS https://nodejs.org/en/docs/guides/
- npm but now, npm comes with node (package manager for javascript)
- bower: `npm install -g bower` (package manager for the project)
- protractor: `npm install -g protractor` (end to end testing)
  - and then `webdriver-manager update`
- karma: `npm install -g karma` (javascript unit testing)
- nvm: `npm install -g nvm` (node version manager)

The recommanded approach seems to save all these packages into the project (--save-dev). I missed this part and read it after having installed all these package. Don't hesitate to do this and to propose it as a pull request.

###  bower components used: 
- angular, angular-loader, angular-mocks-angular-route
- bootstrap which should install jquery as a dependency. Thats also means we will need to migrate to bootstrap for angular (https://angular-ui.github.io/bootstrap/) to remove useless dependency on jquery
- bootstrap-css
- lodash
- restangular

To be able to run "npm install" on windows 10:
- Download and install BuildTools_Full.exe: https://www.microsoft.com/en-us/download/details.aspx?id=40760
- `npm config set msvs_version 2013 --global`
- SET VCTargetsPath=C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120
Windows 10:
Install the latest version of npm (3.3.6 at the time of writing)
Install Python 2.7 from https://www.python.org/download/releases/2.7/ and make sure its on the System Path
Install Visual Studio Community 2015 Edition. (Custom Install, Select Visual C++ during the installation)
Set the environment variable GYP_MSVS_VERSION=2015
Run the command prompt as Administrator
$ npm install (--msvs_version=2015) <-- Shouldn't be needed if you have set GYP_MSVS_VERSION env
If the above steps have not worked or you are unsure please visit http://www.serverpals.com/blog/building-using-node-gyp-with-visual-studio-express-2015-on-windows-10-pro-x64 for a full walkthrough
All Windows Versions
For 64-bit builds of node and native modules you will also need the Windows 7 64-bit SDK
You may need to run one of the following commands if your build complains about WindowsSDKDir not being set, and you are sure you have already installed the SDK:

