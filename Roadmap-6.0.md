
* You can ask your questions in: [[Roadmap 6.0] Questions and discussion]( https://github.com/reportportal/reportportal/issues/265)
* And please vote for related features with 👍🏻 - more likes it has, more priority it gains. 

## Moving to REACT  - **October 2018**
In order stay on the edge of JS development, and extend abilities to build better and more powerful UI, we plan to switch from BackBoneJS to ReactJS.

Contains:
- [#258](https://github.com/reportportal/reportportal/issues/258) [UI][Launches table widget] The column "No defect" is not displayed 

## Moving to POSTGRESQL  - **October 2018**
We plan to switch from MongoDB to PostgreSQL. 

## Management board - **March 2018**

We are planning to add a possibility to sort a projcts by:
* project name (contains, not contains, equals, not equals);
* number of members (greater than or equal, less than or equal, equals);
* number of launches (greater than or equal, less than or equal, equals);
* last launch run (Today, Last 2 days, Last 7 days, Last 30 days, More than 30 days, Custom range);
internal/personal project (internal, personal);
* creation date (Today, Last 2 days, Last 7 days, Last 30 days, More than 30 days Custom range)

On a list view add possibility to sorting data in ascending and descending order

Contains:
[#195](https://github.com/reportportal/reportportal/issues/195) KPI on Management board
[#284](https://github.com/reportportal/reportportal/issues/284)

## Statistics re-calculations
Possibility to change test case status.

## Accounting of methods
[#311](https://github.com/reportportal/reportportal/issues/311) Launch statistics counts & Analysis counts does not match

## [Nested steps (BDD)](https://github.com/reportportal/reportportal/issues/275) -   **March 2017**
Finally, good news for BDD! We start to implement a decision for Behavior Driven Development strategy. If you follow the link, you can find a future design of a `Nested steps`.

https://projects.invisionapp.com/share/6HDXXSBFC#/screens/258229715 

Test item without descendants will be shown as a `Nested step` of a parent test item. Therefore statistic and a defect type will be defined by a parent test. The `Nested steps` will not have a defect type and will not be calculated in statistics. 

Contains:
- [#5](https://github.com/reportportal/reportportal/issues/5) Is it possible to have test step annotations like Allure reports have ? 
- [#83](https://github.com/reportportal/reportportal/issues/83) [BDD] Have a report (dashboard) which allows to see test scenarios and related features, and tests statistic 
- [#13](https://github.com/reportportal/reportportal/issues/13) RP makes each keyword as a separate test in launch 


## [Rerun](https://github.com/reportportal/reportportal/issues/264) 

**Rerun**

`Rerun` is a `retry` on a launch level. This functionality allows a User to update results of the previous launch without `Merge`. Results of a new launch come directly to the already existing launch  with the same name and update the earliest launch with the recent results. 

Contains:
- [#13](https://github.com/reportportal/reportportal/issues/13) Add feature to update test results in scope of one launch [re-run functionality]
- [#20](https://github.com/reportportal/reportportal/issues/20) Add feature to update test results in scope of one launch [re-run functionality]
- [#363](https://github.com/reportportal/reportportal/issues/363 ) RERUN functionality 

## Management board - **March 2018**

We are planning to add a possibility to sort a projcts by:
* project name (contains, not contains, equals, not equals);
* number of members (greater than or equal, less than or equal, equals);
* number of launches (greater than or equal, less than or equal, equals);
* last launch run (Today, Last 2 days, Last 7 days, Last 30 days, More than 30 days, Custom range);
internal/personal project (internal, personal);
* creation date (Today, Last 2 days, Last 7 days, Last 30 days, More than 30 days Custom range)

On a list view add possibility to sorting data in ascending and descending order

Contains:
[#195](https://github.com/reportportal/reportportal/issues/195) KPI on Management board
[#284](https://github.com/reportportal/reportportal/issues/284)


## [Sub-launch view](https://github.com/reportportal/reportportal/issues/259) - **March/April 2018**

This is a principal new view of the launch. You can get a key information about a launch in a short summary page with widgets to get a quick view about launch results.

Sub launch will include the following Sub-launch widgets:

**Launch info widget**  with following info: Name, Number of execution, Level: Launches/Debug, Launch ID, Project name, User ref, Description, Start time, End time, Status, Tags, Statistic, Last modified, Mode, Duration, availability of rerun, AA, Availability of retries, In which filters is included (filters are clickable);

**Widget depended on launch tags**

**Most time-consuming test cases:** Bar chart (X- axis is a number of a test cases, Y-axis is a duration of a test cases), TOP-20

**Most time-consuming test cases:** Tab view (like most failed widget view), TOP-20

**Pie-chart Passing Rate** (status and defect summary in a donut view (prototype is widget Launch execution and issue statistic: P,FS - 100%, AB, PB, IT, ND and custom bugs - 100% )

**BTS widget** 

**Most failed test cases widget TOP-20** - existed version

**Most flaky test cases widget TOP-20** - existed version

**Trend chart of a launch** - for launch in different executions - existed version

**Launches table widget** for previous and following executions of a chosen launch;

**Issue grouping widget** (to group test cases with similar failed reasons and shows stake trace)

**Rerun widget** widget with a list of reruns

**Reties widget** widget with a list of retries of a launch

You will be able to make following action from a sub launch:

- Move to debug/ Move to All launches
- Force finish
- Analysis
- Delete
- Export: PDF, XLS, HTML
- Edit a launch name
- Refresh page

A launch view can be configured. Widgets can be added or removed from a sublaunch view. 

There should be possibility to choose a function: “Set the same configuration for all launches”
Each User can configure his own Sub launch view with his preferences.
By default User can see all widgets on a Sub launch.

Contains:
- [#83](https://github.com/reportportal/reportportal/issues/83) [BDD] Have a report (dashboard) which allows to see test scenarios and related features, and tests statistic
- [#26](https://github.com/reportportal/reportportal/issues/26) Add features to RP from "Cuanto" project
- [#136](https://github.com/reportportal/reportportal/issues/136) Add a filter for linked bugs
- [#96](https://github.com/reportportal/reportportal/issues/96) [WIDGETS] The most time-consuming tests 
- [#74](https://github.com/reportportal/reportportal/issues/74) Create filter based on Test not Launch
- [#186](https://github.com/reportportal/reportportal/issues/186) [Feature Request] Add possibility to create and save filters based on test name of all tests in launch
- [#259](https://github.com/reportportal/reportportal/issues/259) Sub launch view: An alternative board shows summary for the current launch 


## Tree view

And possibilities to viewing of test case on a different environments.
Contains:
 - [#25](https://github.com/reportportal/reportportal/issues/25) Add "Tests History" tab 
 - [#53](https://github.com/reportportal/reportportal/issues/53) Need a hierarchical view with all test suites and test cases with latest results
 - [#62](https://github.com/reportportal/reportportal/issues/62) I need to find Test Case/Suite by name/tag in ALL launches


## Organization and sub-projects
We are planning to add new level under projects

## Status Page
Status page is a default dashboard  with admin information about project. It is the identical page that situated on a Management board. Me plan to refactor that page and  make more useful and informative for Users. 
After refactoring User can get useful widgets, that show dynamic of launches in the cross-section of releases, monthes or configurable filter.   

Contains:
 - [#132](https://github.com/reportportal/reportportal/issues/132) STATUS page: to have default dashboard for the project 


## Portfolio view
Aggregated view of several projects  in a short summary page with widgets to get a quick view about projects results.


## ML 3.0
Enhancement of ML based Auto-Analysis. Provide ability to configure all related parameters. So a new version of auto analysis allows to User make their custom rules, that improves level of results processing and quality of definition defect types. It will also include additional view in defect editor, with suggestions of related fails and prediction of most equal.
 
Contains:
 - [#151](https://github.com/reportportal/reportportal/issues/151) Add possibility to create custom rules for analyzer