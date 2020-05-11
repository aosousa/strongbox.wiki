# Issue Descriptions

## Issue #1 - [Fix strongbox-web-ui installation in Windows](https://github.com/strongbox/strongbox/issues/1690)

The web UI component of the Strongbox system [(strongbox-web-ui)](https://github.com/strongbox/strongbox-web-ui/) was not building properly in Windows operating systems. This component is configured to, after the execution of `npm install`, execute 3 scripts, one of which (patch-antlr4) replaces the occurrences of `var fs = ...` with `var fs = false` in a couple of files (`node_modules/antlr4/CharStreams.js` and `node_modules/antlr4/FileStream.js`). The script was using hardcoded Linux/Unix paths, which was leading to errors when the patch-antlr4 script was executed in a Windows environment.

![Strongbox error](https://i.imgur.com/jeE23Bj.png)

_Figure 1 - Output of `npm install` on a Windows environment before the issue was fixed_

**Source Code Files**:

* `package.json` - specifically line 25, which defines what is executed in the patch-antlr4 script;
* `tools/update-webdriver.js` - no code was changed, but the file was moved to a new `tools` folder created in the root path of the strongbox-web-ui-repository at the request of the repository owner in the issue;
* `tools/antlr4-patch.js` - this file was created to replace the occurrences of `var fs = ...` with `var fs = false` in the files mentioned in the description above. This is the script that is now called by the patch-antlr4 script in `package.json`.

**Fix Source Code**: `antlr4-patch.js` file was created inside the new `tools` folder. This file uses the NPM package [replace-in-file](https://www.npmjs.com/package/replace-in-file) to replace portions of text in one or more files. In this case in particular, it replaces the occurrences of `var fs = ...` with `var = false` in two files: `node_modules/antlr4/CharStreams.js` and `node_modules/antlr4/FileStream.js`.

Contents of antlr4-patch are as follows:

````
const replace = require('replace-in-file');
const options = {
    files: ['./node_modules/antlr4/CharStreams.js', './node_modules/antlr4/FileStream.js'],
    from: /var fs.*/g,
    to: 'var fs = false'
};

replace(options)
    .then(results => {
        console.log('Replacement results:', results);
    })
    .catch(error => {
      console.log('Error occurred:', error);
    });
````

![](https://i.imgur.com/EjPqUYz.png)

_Figure 2 - Output of `npm install` on a Windows environment after the issue was fixed_

**Design of the fix:** As fixing this was of extreme importance before starting on other issues that were better fits for the theme of the practical assignment, we immediately presented the problem in the repository's owners' [chat](https://chat.carlspring.org/) to see if it was something on our end, or if it was an issue with the repository. After presenting and discussing the problem, they discovered that it was indeed an issue with the repository. As Windows environments tend to not be the primary focus of this repository, it was left undetected for a while. We were then asked if we would like to solve the problem, as it was a relatively easy fix, and a good issue to learn how to contribute to this repository in specific before moving on to other issues, so that it would not be a stumbling block by then.

After we agreed to work on this issue, it was created on the repository's issue list by one of its owners, and we followed the list of tasks that was added to the issue. We read the documentation of the npm package suggested ([replace-in-file](https://www.npmjs.com/package/replace-in-file)), and started working on the fix as detailed in the previous section.

After implementing the fix for this issue, we tried installing the repository's dependencies once again by running the `npm install` command, and sure enough it was successful: files `node_modules/antlr4/FileStream.js` and `node_modules/antlr4/CharStreams.js` had their contents replaced. However, this fix would be worthless if we just fixed it on Windows but ended up leading to errors on environments that did not have this problem in the first place, such as Linux or MacOS ones. So, we tested this fix on those environments before proceeding with a pull request, and we got successful results once again.

![](https://i.imgur.com/b2phtNh.png)

_Figure 3 - Activity diagram representing the behavior of `npm install` after the issue was fixed_

The fix was then submitted and approved in [this pull request](https://github.com/strongbox/strongbox-web-ui/pull/34).

***

## Issue #2 - [Create a dashboard which shows live graphs of the current cpu, ram and some jvm stats](https://github.com/strongbox/strongbox/issues/1697)

_Note: It should be noted that while RAM is also mentioned in the issue title and the list of tasks in the issue itself, it was later discovered that RAM usage statistics are actually not available through the Strongbox REST API, so it was not considered for this issue in the end._

The Strongbox web view should have a dashboard page displaying a line chart each of the following statistics: CPU usage of the Strongbox service process, JVM (Java Virtual Machine) live threads used by the Strongbox service process, and JVM memory used by the Strongbox service. The information in these charts should be updated every 2 seconds, and the first record in the charts should be deleted from the data array after the first minute of requests is complete. After that, the first record in the data array is removed with every new request.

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

**Fix Source Code**: These new Angular components were created to display the CPU and JVM statistics line charts. These component folders include an HTML template, a .scss file for styling purposes, a .spec.ts file used for component unit testing, and finally the actual Angular component (in a TypeScript file). An Angular service was also created in order to provide easy access to the Strongbox REST API endpoints to obtain the required information to display in the line charts.

All of these components (`CpuStatsComponent`, `JvmLiveThreadsStatsComponent`, and `JvmMemoryStatsComponent`) poll the appropriate endpoint from the service mentioned above every 2 seconds to update the data arrays used to populate the line charts. After the first minute of requests has passed, the first record in these arrays is eliminated, making it so they always have a maximum of 30 elements. A kill switch was also added to all of these components, specifically through the Angular ngOnDestroy lifecycle hook so that no further polling is done after the user navigates to another page in the web view.

The core and app routing modules (described in the source code files section above) were also changed to include the ChartsModule required for the line charts and to add the route used for the dashboard page, respectively.

**Design of the fix:** As with in the first issue, we first brought up the problem to the repository's owners in their chat, namely the fact that there was a tab for a Dashboard page on the website, but the page itself did not exist, returning only a 404 Not Found error. The owners said that it was only a placeholder button, and that nothing for the page itself was added to the code at that time. We were asked if we would like to work on that, as the Strongbox API already had an endpoint to get the resource usage of the Strongbox process. Sure enough, we agreed and the issue was created on the repository, with a very detailed list of tasks to follow.

We first made some tests with the npm package suggested to create the graphs themselves ([ng2-charts](https://github.com/valor-software/ng2-charts)) to better understand how it worked, and from there started to implement the fix as described in the previous section. 

During this implementation process, we got into contact with the repository owners again to get a better idea of how this page should work. Should we have a tabbed view where each tab would show one specific graph? Should all of the graphs be presented in one page instead? We received a mockup of the page shortly after, which we used to guide our implementation of the page, and is presented below.

![](https://i.imgur.com/5HXzJsf.png)

_Figure 4 - Mockup of the Strongbox dashboard page_

After completing our implementation of the page following the steps presented in the previous section, we presented our results to the owners in the form of a screenshot of the page at that time, which is displayed below:

![](https://i.imgur.com/897PDm4.png)

_Figure 5 - Initial implementation of the Strongbox dashboarg page_

The owners agreed that the implementation of the graphs was as they expected, and required only some minor visual changes to the graphs before the pull request was created. After those were put in place, we ended up with the following design:

![Dashboard Page](https://i.imgur.com/hEtd450.png)

_Figure 6 - Strongbox dashboard page that was approved by the owners of the repository_

![](https://i.imgur.com/DnwRzCH.png)

_Figure 7 - Activity diagram representing the Dashboard page behavior_

The feature was then submitted and approved in [this pull request](https://github.com/strongbox/strongbox-web-ui/pull/36).

***

## Issue #3 - [Boot screen should actually countdown the remaining seconds until reconnect](https://github.com/strongbox/strongbox/issues/1694)

The [(strongbox-web-ui)](https://github.com/strongbox/strongbox-web-ui/) component can run independently from [(strongbox/strongbox)](https://github.com/strongbox/strongbox) during the development. When you start strongbox-web-ui via `npm start` or `ng serve` it becomes accessible at `localhost:4200`. When you hit that address you will see the "booting" screen which will try to connect to the backend at `localhost:48080` so it can report on the booting progress.

Before the fix, if the front-end module could not connect to the backend for some reason (i.e. it's down or not ready to accept incoming requests) it will constantly try to reconnect, displaying a message saying how many seconds it will wait before retrying again.

![strongbox-web-ui before the fix](https://user-images.githubusercontent.com/2303663/75832599-3d7d9b00-5dbf-11ea-9fe0-a2045b599c9b.png)

_Figure 8 - Reported message while the backend is unavailable_

To improve the reported message, it's necessary to make a timer to update the message on every second so that it would show "retrying in X-1 s" until it hits 0, or until something interrupts the timer (like the `this.destroy$` kill switch). This can be achieved using [`rxjs`](https://www.learnrxjs.io/).

**Source Code Files**:

* `boot.progress.service.ts` - specifically on the method connect(), on `retryWithConsecutiveBreak` parameter, which defines when the callback function `onRetry` is invoked;

**Fix Source Code**: We had to import some functions of `rxjs` library, specifically `timer`, `take`, `finalize`. We made a new method called `propagateRetryMessage` which accepts a `RetryAttempt` argument.
After that, we call this `propagateRetryMessage(attempt)` method from `onRetry`, in `retryWithConsecutiveBreak` parameter.
The solution involved print a message every second after each retry connection. We included a message 'Connecting...' after the timer hits 0.

The implementation of the solution is below:
```
private propagateRetryMessage(attempt: RetryAttempt) {
    // set boot state to retry
    this.state$.next(BootState.RETRY);

    let retryInSeconds = Math.round(attempt.delay / 1000) - 1;

    timer(0, 1000)
        .pipe(
            take(retryInSeconds),
            finalize(() => {
                of(null)
                    .pipe(delay(850), takeUntil(this.destroy$))
                    .subscribe(() => this.message$.next('Connecting...'));
            }),
            takeUntil(this.destroy$)
        )
        .subscribe((number) => {
            const remainingTime = retryInSeconds - number;
            this.message$.next(`Backend is down - retrying in ${remainingTime}s`);
        });
}
```

**Design of the fix:** Contrary to the first two issues, which were brought up by ourselves, we found this one in the repository's list of issues. We talked to the owners of the repository to see if we could work on it, but they explained to us that it was actually brought up by a student working on a similar practical assignment for their university - contribute to open source repositories. Being in the same position as this student, we completely understood and set that issue aside for a while. However, after a few weeks without updates to the issue, and no response from the student to the owners' enquiries in the chat, we figured it would be worth a shot to ask them again if we could now work on the issue then, and sure enough they agreed.

As mentioned in the issue, the main code for the booting screen is located in `boot-progress.service.ts`, so the first step was to look at that file and understand how the "Backend is down - retrying in ..." message was displayed, and how we could change this service in order to update every second, instead of after another unsuccessful attempt at connecting with the back-end.

After successfully understanding what methods in this file were the most important and which ones we had to change, a solution was reached following the steps described in the previous section.

![](https://i.imgur.com/aaV5MCI.png)

_Figure 9 - Activity diagram representing the behavior of this page after our fix_

The fix was then submitted and approved in [this pull request](https://github.com/strongbox/strongbox-web-ui/pull/38).