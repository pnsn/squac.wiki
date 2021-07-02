__SQUAC__ Seismic Quality Assessment Console is built from:

[__squac__](https://github.com/pnsn/squac/wiki) the web app with dashboards and alarms.  [squac.pnsn.org](https://squac.pnsn.org)  
[__squacapi__](https://github.com/pnsn/squacapi/wiki) an API for interacting with the backend database of billions of measurements from dozens of metrics on thousands of channels.  [squacapi.pnsn.org](https://squacapi.pnsn.org)    
[__squacapi_client__](https://github.com/pnsn/squacapi_client/wiki) the user friendly python client that makes reading from/writing to the squac database easy.  Great for data mining.

# squac  ([squac.pnsn.org](https://squac.pnsn.org))

[Organizations and User Roles](#Organizations_and_User_Roles)\
[Channel groups](#Channel_groups)\
[Monitors](#Monitors)\
[Dashboards](#Dashboards)

<img alt="Squac_navigation_bar" class="right" src="https://user-images.githubusercontent.com/8429800/124325722-0269b400-db3a-11eb-8370-3aec7ec38840.jpg" width=700 />

### <a id="Organizations_and_User_Roles"></a> Organizations and User Roles
[squac.pnsn.org/organizations](https://squac.pnsn.org/organizations) can be navigated to via the orange circle at the top right.  If you've been invited to use squac, check to see if there's an organization you'd fit into and then email that org's admin who can give you a user account and assign you a role.<br>
User roles are additive:<br>
**Viewer** - can see all resources.<br>
**Reporter** - can create dashboards, channel groups, and monitors.<br>
**Contributor**- can add metrics and measurements.<br>
**Organization Admin**- Can add users and assign roles.<br>


### <a id="Channel_groups"></a> Channel groups
Setting up a channel group is straight forward.  Regular expressions are allowed for channels in the search, e.g. [E,H]?Z, ??Z.

### <a id="Monitors"></a> Monitors

Monitors allow users to be notified when the measurements for metrics fall outside of prescribed ranges, or when measurements are missing.

Clicking on the blue &nbsp;>&nbsp; will expand a monitor and allow owners to edit existing monitors.

<img alt="Squac_navigation_bar" class="right" src="https://user-images.githubusercontent.com/8429800/124326735-cafc0700-db3b-11eb-959d-45cbb84c1f76.jpg" width=700 />
<br><br>

Monitors have three levels that can be set by navigating to [notifications settings](https://squac.pnsn.org/user/notifications) via the user panel (orange circle in upper right).  There users can set the action for each level as well as email recipients.  Each level can have an email sent out to just the user or multiple users, or no email at all and **_In Alarm_** is displayed on the [monitors](https://squac.pnsn.org/monitors) page.  Notifications happen when a monitor goes from being not in alarm to being in alarm and gets reset when it goes back to being not in alarm.  So for example, if a station goes down for a week and a monitor is set up to look over the last hour, email(s) gets sent out only once.  Monitors can report on the (count, sum, avg, min, max) of measurements over the designated time window.  They can be set up to be greater than, less than, or within a band.  The "inclusive" checkmark allows users to toggle between being in alarm when the values are within the band (inclusive) and outside of the band (not inclusive).

**Setting up example monitors:**

Alarm when none of the 28 channels in the group "Seattle HNZ" have uploaded a measurement for the hourly_mean metric in the last 12 hours- don't send an email, just display _In Alarm_ on the monitors page:<br>

<u>_Upload of hourly_mean for Seattle strong motions_</u> <br>
Will be in alarm when the <u>_count_</u> of <br>
<u>_hourly_mean_</u> for <br>
<u>_&nbsp;28&nbsp;_</u> or more channels in <br>
<u>_Seattle HNZ (28 channels)_</u> breaches the <br> 
set triggers in the last <u>_&nbsp;12&nbsp;_</u> <br>
<u>_hours_</u> <br>
Level: <u>_&nbsp;1&nbsp;_</u>   Min: <u>_&nbsp;1&nbsp;_</u>   Max: (blank) <br>
(Save) <br>

Alarm when the hourly_mean of at least 1 out of 3 channels in the group "DOSE HH channels" exceeds 0.1 cm/s^2 averaged over the last 2 days- send me and Bob emails (a level 3 [notification](https://squac.pnsn.org/user/notifications) I previously set up): <br>

<u>_DOSE hourly_mean maximum_</u> <br>
Will be in alarm when the <u>_max_</u> of <br>
<u>_hourly_mean_</u> for <br>
<u>&nbsp;1&nbsp;</u> or more channels in <br>
<u>_DOSE HH channels (3 channels)_</u> breaches the <br> 
set triggers in the last <u>&nbsp;48&nbsp;</u> <br>
<u>_hours_</u> <br>
Level: <u>&nbsp;3&nbsp;</u>   Min: (blank)   Max: <u>&nbsp;0.1&nbsp;</u> <br>
(Save) <br>


### <a id="Dashboards"></a> Dashboards


