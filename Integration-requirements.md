Dear contributors,

We are really pleased to see you interested in contributing. But to avoid unpleasant end-user experience we have to establish certain requirements for integrations listed on our landing page.

# Required properties
Your integration should support the following properties:
|  Property        |      Aliases     | Value            | Description                                                        |
|------------------|------------------|------------------|--------------------------------------------------------------------|
| rp.api.key       | rp.uuid, RP_UUID | string           | **Required.** API token of user.                                   |
| rp.endpoint      | RP_ENDPOINT      | string           | **Required.** URL of web service, where requests should be send.   |
| rp.launch        | RP_LAUNCH        | string           | **Required.** The unique name of Launch (Run). Based on that name a history of runs will be created for particular name. |
| rp.project       | RP_PROJECT       | string.          | **Required.** Project name to identify scope                       |
| rp.mode          | RP_MODE          | [DEFAULT, DEBUG] | ReportPortal provides possibility to specify visibility of executing launch. Currently two modes are supported: DEFAULT - all users from project can see this launch; DEBUG - all users except of Customer role can see this launch (in debug sub tab). Note: for all java based clients (TestNG, Junit) mode will be set automatically to "DEFAULT" if it is not specified. |
| rp.skipped.issue | RP_SKIPPED_ISSUE | [true, false]    | ReportPortal provides feature to mark skipped tests as not 'To Investigate' items on WS side. Parameter could be equal boolean values: TRUE - skipped tests considered as issues and will be marked as 'To Investigate' on Report Portal. FALSE - skipped tests will not be marked as 'To Investigate' on application. |
| rp.attributes    | RP_ATTRIBUTES, RP_LAUNCH_ATTRIBUTES | string | Set of attributes for specifying additional meta information for current launch. Format: key:value;value;build:12345-6. Attributes should be separated by “;”, keys and values - “:”. | 
| rp.description   | RP_DESCRIPTION, RP_LAUNCH_DOC | string | Launch description.                                              |

# Required functionality
## Analytics
As integration networks grows but our resources are still limited we need to know how often users prefer one or another integration. This information helps us focus on the most important integrations and decide about support of rarely used integrations and language versions. Therefore this information is mandatory if you want us to promote your integration. There is no any lower limit of popularity to be approved, this information will just help us to make decisions about effort investment in case of feature and support requests from community.