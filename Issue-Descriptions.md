# Issue Descriptions

## Issue #1 - [Fix strongbox-web-ui installation in Windows](https://github.com/strongbox/strongbox/issues/1690)

The web UI component of the Strongbox system [(strongbox-web-ui)](https://github.com/strongbox/strongbox-web-ui/) was not building properly in Windows operating systems. This component is configured to, after the execution of `npm install`, execute 3 scripts, one of which (patch-antlr4) replaces the occurrences of `var fs = ...` with `var fs = false` in a couple of files (`node_modules/antlr4/CharStreams.js` and `node_modules/antlr4/FileStream.js`). The script was using hardcoded Linux/Unix, which was leading to errors when the patch-antlr4 script was executed in a Windows environment.

![Strongbox error](https://i.imgur.com/jeE23Bj.png)

_Figure 1 - output of `npm install` on a Windows environment before the issue was fixed_

**Source Code Files**:

* `package.json` - specifically line 25, which defines what is executed in the patch-antlr4 script;
* `tools/update-webdriver.js` - no code was changed, but the file was moved to a new `tools` folder created in the root path of the strongbox-web-ui-repository at the request of the repository owner in the issue;
* `tools/antlr4-patch.js` - this file was created to replace the occurrences of `var fs = ...` with `var fs = false` in the files mentioned in the description above. This is the script that is now called by the patch-antlr4 script in `package.json`.

**WIP: Design of the fix**

**Fix Source Code**: `antlr4-patch.js` file was created inside the new `tools` folder. This file uses the NPM package [replace-in-file](https://www.npmjs.com/package/replace-in-file) to replace portions of text in one or more files. In this case in particular, it replaces the occurrences of `var fs = ...` with `var = false` in two files: `node_modules/antlr4/CharStreams.js` and `node_modules/antlr4/FileStream.js`.

![antlr4-patch.js](https://i.imgur.com/eDB5xg5.png)

_Figure 3 - antlr4-patch.js file created for this issue_

![](https://i.imgur.com/EjPqUYz.png)

_Figure 4 - output of `npm install` on a Windows environment after the issue was fixed_

This fix was then submitted and approved in [this pull request](https://github.com/strongbox/strongbox-web-ui/pull/34).

***

## Issue #2 - [Create a dashboard which shows live graphs of the current cpu, ram and some jvm stats](https://github.com/strongbox/strongbox/issues/1697)

_Note: It should be noted that while RAM is also mentioned in the issue title and the list of tasks in the issue itself, it was later discovered that RAM usage statistics are actually not available through the Strongbox REST API, so it was not considered for this issue in the end._

The Strongbox web view should have a dashboard page displaying a line chart each of the following statistics: CPU usage of the Strongbox service process, JVM live threads used by the Strongbox service process, JVM memory used by the Strongbox service. The information in these charts should be updated every 2 seconds, and the first record in the charts should be deleted from the data array after the first minute of requests is complete. After that, the first record in the data array is removed with every new request.

**Source Code Files:**

* All of the files inside `src/app/modules/dashboard`, particularly:
    * `/pages/dashboard/` folder - Main Angular component and HTML template for this page. The HTML template of this component references the sub components created (1 per statistic displayed), mentioned below:
        * `/pages/dashboard/components/cpu-stats` folder - Angular component and HTML page to display the CPU stats line chart
        * `/pages/dashboard/components/jvm-live-thread-stats` folder - Angular component and HTML page to display the JVM 
live threads stats line chart
        * `/pages/dashboard/components/jvm-memory-stats` folder - Angular component and HTML page to display the JVM memory usage stats line chart
    * `/services/dashboard-metrics.service.ts` - Angular service to create HTTP requests to the Strongbox REST API endpoints containing the needed information for the line charts
    * `/dashboard-routing.module.ts` - Angular module to configure routing and access control to the dashboard component
* `src/app/modules/dashboard/dashboard.module.ts` - Module created for the dashboard page. This file is used to set the required imports for the page to work properly (e.g. the ChartsModule from the [ng2-charts](https://valor-software.com/ng2-charts/) package), to declare the components that the module requires (`DashboardComponent`, `CpuStatsComponent`, `JvmLiveThreadsStatsComponent`, `JvmMemoryStatsComponent`), as well as the service providers required (`DashboardMetricsService`)
* `src/app/app.routing.module.ts` - This file was updated to add the `admin/dashboard` route used for the new dashboard page

**WIP: Design of the fix**

**Fix Source Code**: These new Angular components were created to display the CPU and JVM statistics line charts. These component folders include an HTML template, a .scss file for styling purposes, a .spec.ts file used for component unit testing, and finally the actual Angular component (in a TypeScript file). An Angular service was also created in order to provide easy access to the Strongbox REST API endpoints to obtain the required information to display in the line charts.

All of these components (`CpuStatsComponent`, `JvmLiveThreadsStatsComponent`, and `JvmMemoryStatsComponent`) poll the appropriate endpoint from the service mentioned above every 2 seconds to update the data arrays used to populate the line charts. After the first minute of requests has passed, the first record in these arrays is eliminated, making it so they always have a maximum of 30 elements. A kill switch was also added to all of these components, specifically through the Angular ngOnDestroy lifecycle hook so that no further polling is done after the user navigates to another page in the web view.

The core and app routing modules (described in the source code files section above) were also changed to include the ChartsModule required for the line charts and to add the route used for the dashboard page, respectively.

![Dashboard Page](https://i.imgur.com/hEtd450.png)

_Figure - Strongbox dashboard page_

This fix was then submitted and approved in [this pull request](https://github.com/strongbox/strongbox-web-ui/pull/36).