#Tools To Install

## Slack ( Team Communication )
* [build-cool-stuff.slack.com](https://build-cool-stuff.slack.com/)

## Dev Shell, use the latest 5.x version)
### NodeJS ( Development Shell )
* [nodejs.org](https://nodejs.org/dist/latest-v5.x/)

## IDEs
### Git Desktop ( Source Control )
* [desktop.github.com](https://desktop.github.com/)

### IDE ( Write Code )
* [Webstorm](https://www.jetbrains.com/webstorm/download/) - 32bit friendly
* [Atom](https://atom.io/)
  * [Atom Suggested Packages](/EMC-UI/hackemc/wiki/Atom-Suggested-Packages)
* [Visual Code](https://code.visualstudio.com/)

## Package Managers / Tools
* npm (installed as part of Node.js)
* [Ruby](http://rubyinstaller.org/)
* bower - `npm install -g bower` 
* yeoman - `npm install -g yo`
* grunt - `npm install -g grunt-cli`
* sass for grunt - `npm install -g grunt-sass`


## Debug tools
* [Robomongo](https://robomongo.org/download) - GUI tool for Mongo
* Chrome 

## Test Run (to make sure you've got everything installed and working correctly)
use git to clone, emc-ui project

* `git clone ssh://git@ucas-stash.lss.emc.com/cuc/emc-ui.git`
* `cd emc-ui`
* `npm install`
* `bower install`
* `grunt serve`

hit `http://localhost:9000` in Chrome and verify that EMC-UI comes up.