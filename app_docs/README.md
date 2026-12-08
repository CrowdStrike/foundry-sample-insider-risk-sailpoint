# Foundry Sample Insider Risk - SailPoint

Organizations face critical security challenges when employees leave and have elevated access to sensitive data. 
The sample Foundry Insider Risk SailPoint helps automate the process of monitoring leaving employees.
This application helps teams:

* Monitor high-risk individuals who may pose insider threats.
* Automatically track employees during their departure process.
* Enhance protection of sensitive data during critical transition periods.
* Maintain security oversight for users with privileged access.

This app illustrates the following functionality amongst other components:
* Fetch Leaving/departing employees data from [SailPoint](https://www.sailpoint.com/).
* Add employees to Identity Protection watchlist and AD group using Workflow built-in actions for enhanced monitoring capabilities.
* Remove employees from Identity Protection watchlist and AD group using Workflow built-in actions after 30 days of their departure date.

## Foundry capabilities used

* **API-Integration** Used to connect to SailPoint API to get leaving employee data.
* **Function** To fetch employee linked accounts. If a departing user is an admin, they have a regular account with email and an administrative account without the email.
* **Saved-Search** Query departing employees data
* **Workflow templates** Workflow to execute API-Integrations to get leaving employees data from SailPoint and add/remove employees to/from Identity Protection watchlist.

## Prerequisites

* **Falcon Foundry, Falcon Insight XDR, Falcon Next-Gen SIEM, or Charlotte Agentic SOAR.** Any one of these lets you [install Falcon Foundry apps](https://docs.crowdstrike.com/access?ft:originId=y3b1305d). The base [execution entitlement tier](https://docs.crowdstrike.com/access?ft:originId=oe5fed33) includes 10,000 action executions a month. The two workflows run once a day and use actions for every departing employee they find.
* **Falcon Identity Protection.** The workflows look up each departing employee's identity, add them to the Identity Protection watchlist, and later remove them.
* **Falcon Next-Gen SIEM.** The add workflow runs a saved search and stores the departing employees in a `departing_employees.csv` lookup file so you can query them in Falcon Next-Gen SIEM.
* **SailPoint API client.** You need your SailPoint API host and the client ID and secret of a SailPoint `API Client for integrations`. The app asks for them at install time and calls the SailPoint search API to find employees with an end date in the next 180 days.
* **Active Directory group.** Create an Active Directory group for departing employees before you install. The workflows ask for it as the target group, then add departing employees to it and remove them 30 days after their departure date.
* **Scopes.** The app asks for **Identity Protection GraphQL: write**, **Identity Protection Assessment: read**, and **Identity Protection Entities: read**. Its function uses them to query Identity Protection for each departing employee's linked accounts, such as a separate admin account without an email address, so those accounts get the same treatment.
* **Roles.** Installing needs App User, App Developer, or Falcon Administrator. The app defines no roles of its own, so anyone in the CID can use it once it's installed.

## Install App Configuration

When you install this app, you will be prompted for app configuration. Your configuration should look similar to the following.
* (API-Integration) SailPoint API credentials:
   * **SailPoint host**: Your SailPoint host (ex: `test-partner.api.identitynow-demo.com`)
   * **ClientId** Your SailPoint API client Id
   * **ClientSecret** Your SailPoint API client secret

     **Example**:
     ![SailPoint API-Integration Configuration](images/sailpointCreds.png)

* (Workflow) 'Add Sailpoint leavers to IDP and AD group' & 'Remove SailPoint leavers from IDP and AD group' configuration:
   * **Target Group**: Leavers Active Directory group name

     **Example**:
     ![Workflow Configuration](images/workflowConfig.png)

> [!NOTE]
>
> You will notice the same configurations been asked a couple of times. This is because there are two workflows (Add Sailpoint leavers to IDP and AD group & Remove SailPoint leavers from IDP and AD group) using the same configurations.


## Usage

After installing the app, go to **Fusion SOAR** > **Workflows** to see the workflows for Insider Threat. 

The source code for this app can be found on GitHub: <https://github.com/CrowdStrike/foundry-sample-insider-risk-sailpoint>. 