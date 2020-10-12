## Intro

http://changelog.lizmap.com is a nice project to show off some new features, base on the [prj.app](https://github.com/kartoza/prj.app) project.
This project is used as well by QGIS : https://changelog.qgis.org

## Tips

If we are using http://changelog.lizmap.com with automatic harvesting : 

* Nice to read how to format a changelog entry : https://github.com/qgis/QGIS/wiki/Changelog-Workflows#conventions-for-changelog-entries
* From https://github.com/qgis/QGIS/wiki/Changelog-Workflows

## Workflow 

* In the list of closed PR : https://github.com/3liz/lizmap-web-client/pulls?q=is%3Apr+is%3Aclosed+base%3Amaster
* Add the `changelog` label when needed
* Check the content is nicely formatted
* On http://changelog.lizmap.com
  * Go in the a specific version of LWC
  * Click on the GitHub cat at the top to harvest from GitHub
  * Choose label `changelog`, state `Closed` and the category `General`
* Visit https://github.com/3liz/lizmap-web-client/issues?q=label%3Achangelog+is%3Aclosed and change the label for all from `changelog` to `changelog-harvested` or it will be harvested again the next time
