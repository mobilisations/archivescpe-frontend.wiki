## Synopsis
Archvivescpe-frontend uses classic javascript components arround angularJS.


###  you will need to install:
- NodeJS https://nodejs.org/en/docs/guides/
- npm but now, npm comes with node (package manager for javascript)
- bower: `npm install -g bower` (package manager for the project)
- protractor: `npm install -g protractor` (end to end testing)
  - and then `webdriver-manager update`
- karma: `npm install -g karma` (javascript unit testing)
- nvm: `npm install -g nvm` (node version manager)
- selenium: 
    - npm install selenium
    - npm install selenium-webdriver
    - npm install selenium-standalone@latest -g
    - npm install -g selenium-server
 

The recommanded approach seems to save all these packages into the project (--save-dev). I missed this part and read it after having installed all these package. Don't hesitate to do this and to propose it as a pull request.

###  bower components used: 
- angular, angular-loader, angular-mocks-angular-route
- bootstrap which should install jquery as a dependency. Thats also means we will need to migrate to bootstrap for angular (https://angular-ui.github.io/bootstrap/) to remove useless dependency on jquery
- bootstrap-css
- lodash
- restangular

### To be able to run "npm install" on windows 10:
- Download and install BuildTools_Full.exe: https://www.microsoft.com/en-us/download/details.aspx?id=40760
- `npm config set msvs_version 2013 --global`
- SET VCTargetsPath=C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\V120
Windows 10:
- Install the latest version of npm (3.3.6 at the time of writing)
- Install Python 2.7 from https://www.python.org/download/releases/2.7/ and make sure its on the System Path
- Install Visual Studio Community 2015 Edition. (Custom Install, Select Visual C++ during the installation)
- Set the environment variable GYP_MSVS_VERSION=2015
- Run the command prompt as Administrator
- $ npm install (--msvs_version=2015) <-- Shouldn't be needed if you have set GYP_MSVS_VERSION env
- If the above steps have not worked or you are unsure please visit http://www.serverpals.com/blog/building-using-node-gyp-with-visual-studio-express-2015-on-windows-10-pro-x64 for a full walkthrough
All Windows Versions
- For 64-bit builds of node and native modules you will also need the Windows 7 64-bit SDK
You may need to run one of the following commands if your build complains about WindowsSDKDir not being set, and you are sure you have already installed the SDK:
- If installing the SDK you have `Some Windows SDK components require the RTM .NET Framework 4. Setup detected a pre-release version of the .NET Framework 4.`
THEN:
It turns out that it looks at these two strings in the registry:

`HKEY_LOCAL_MACHINE\SOFTWARE\Wow6432Node\Microsoft\NET Framework Setup\NDP\v4\Client\Version`
`HKEY_LOCAL_MACHINE\SOFTWARE\Wow6432Node\Microsoft\NET Framework Setup\NDP\v4\Full\Version
On my Windows 10 machine, these currently are both 4.6.00079. The installer doesn't seem to like this value. I temporarily replaced both of them with the string 4.0.30319 in regedit to match the value from InstallPath, and that seemed to do the trick. And of course, when I was finished, I put them back the way they originally were.`
Don't forget to apply this trick on all keys and all subkeys of Client and Full keys.

However, I did not have permission to change those values, so it was a bit tricky. I right-clicked on the Client key, chose Permissions, and clicked Advanced. Then I changed the owner to my user account instead of TrustedInstaller. This allowed me to add permissions for Full Control for myself so I could modify the Version value. I repeated the same process on the Full key. After the installer completed successfully, I put the original version values back in (4.6.00079), deleted the permissions I added for myself, and restored the owner to TrustedInstaller (to do that, type NT SERVICE\TrustedInstaller as the username).
