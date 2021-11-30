__SQUAC__ Seismic Quality Assessment Console is built from:

[__squac__](https://github.com/pnsn/squac/wiki) the web app with dashboards and alarms.  [squac.pnsn.org](https://squac.pnsn.org)  
[__squacapi__](https://github.com/pnsn/squacapi/wiki) an API for interacting with the backend database of billions of measurements from dozens of metrics on thousands of channels.  [squacapi.pnsn.org](https://squacapi.pnsn.org)    
[__squacapi_client__](https://github.com/pnsn/squacapi_client/wiki) the user friendly python client that makes reading from/writing to the squac database easy.  Great for data mining.

Request an account & questions: squac-help@uw.edu

# squac  ([squac.pnsn.org](https://squac.pnsn.org))

[Organizations and User Roles](#Organizations_and_User_Roles)\
[Channel groups](#Channel_groups)\
[Metrics](#Metrics)\
[Monitors](#Monitors)\
[Dashboards](#Dashboards)

### <a id="Organizations_and_User_Roles"></a> Organizations and User Roles

<img alt="Squac_navigation_bar" class="right" src="https://user-images.githubusercontent.com/8429800/124325722-0269b400-db3a-11eb-8370-3aec7ec38840.jpg" width=700 />
<br>

[squac.pnsn.org/organizations](https://squac.pnsn.org/organizations) can be navigated to via the orange circle at the top right.  If you've been invited to use squac, check to see if there's an organization you'd fit into and then email that org's admin who can give you a user account and assign you a role.  If you'll need your own organization, email squac@uw.edu.
<br>
User roles are additive:<br>
**Viewer** - can see all resources that are public, within their organization, and their own.<br>
**Reporter** - can create dashboards, channel groups, and monitors.<br>
**Contributor**- can add metrics and measurements.<br>
**Organization Admin**- can add users and assign roles.<br>


### <a id="Channel_groups"></a> Channel groups
Setting up a channel group is straight forward.  Regular expressions are allowed for channels in the search, e.g. [E,H]?Z, ??Z.

### <a id="Metrics"></a> Metrics
<img alt="Squac_navigation_bar" class="right" src="https://user-images.githubusercontent.com/8429800/124330381-24ffcb00-db42-11eb-8872-2871c892a3f7.jpg" width=700 />
<br><br>

On the [metrics](https://squac.pnsn.org/metrics) page, users can find overviews of all metrics.  The link under **Info** points to more detailed descriptions.  Metrics can be edited and added here.  Sample rates are in seconds.

[List of metrics](https://github.com/pnsn/station_metrics/blob/master/station_metrics.md) as of Nov 2021, externally contributed metrics not included.

### <a id="Monitors"></a> Monitors

Monitors allow users to be notified when the measurements for metrics fall outside of prescribed ranges, or when measurements are missing.

Clicking on the blue &nbsp;>&nbsp; will expand a monitor and allow owners to edit existing monitors.

<img alt="Squac_navigation_bar" class="right" src="https://user-images.githubusercontent.com/8429800/124326735-cafc0700-db3b-11eb-959d-45cbb84c1f76.jpg" width=700 />
<br><br>

Monitors have three levels that can be set by navigating to [notifications settings](https://squac.pnsn.org/user/notifications) via the user panel (orange circle in upper right).  There users can set the action for each level as well as email recipients.  Each level can have an email sent out to just the user or multiple users, or no email at all and **_In Alarm_** is displayed on the [monitors](https://squac.pnsn.org/monitors) page.  Notifications happen when a monitor goes from being not in alarm to being in alarm and gets reset when it goes back to being not in alarm.  So for example, if a station goes down for a week and a monitor is set up to look over the last hour, email gets sent out only once.  Monitors can report on the (count, sum, avg, min, max) of measurements over the designated time window.  They can be set up to be greater than, less than, or within a band.  The "inclusive" checkmark allows users to toggle between being in alarm when the values are within the band (inclusive) or outside of the band (not inclusive).  

Monitors use measurement starttimes and are run every hour at 5 min past the hour querying at minute 0.  So if you want to poll a metric with hourly granularity "over the last 2 hours", at 4:05 it will query measurements with starttimes between 2:00 and 4:00, i.e. measurements with starttimes = 2:00 and 3:00 (assuming the hourly metric uses starttime=??:00:00).

**Examples of setting up monitors:**

*Left*: Alarm when none of the 28 channels in the group "Seattle HNZ" have uploaded a measurement for the hourly_mean metric in the last 12 hours- don't send an email, just display _In Alarm_ on the monitors page (a level 1 notification I set up):<br>

*Right*: Alarm when the hourly_max of at least 1 out of 3 channels in the group "DOSE HH channels" falls outside of 2 cm/s^2 averaged over the last 48 hours- send me and Bob an email (a level 3 notification I set up): <br>

<img alt="Squac_monitors_setup" class="right" src="https://user-images.githubusercontent.com/8429800/124630421-465d0180-de37-11eb-9788-ef1050e7aad3.jpg" width=700 />
<br><br>

**Note:**
Monitor features we are currently working on: "Include which channels are breaching threshold in the alarm email" and "Alarm me whenever any one channel in this channel group breaches threshold".

### <a id="Dashboards"></a> Dashboards

Users can create any number of four different widget types: Tables, Timelines, Time series, and Maps.
 
<hr/>

*Creating widgets within the dashboard:*

This is fairly straightforward.  First select the widget type and what type of statistic to display, e.g. mean, 95th percentile.  The available pre-calculated statistics are shown on the right.  Then the metric(s), then the channel group, then the thresholds.  Once the widget is created, users choose the time window and granularity (raw data, daily archive, monthly archive) to display.

<img alt="Dashboard_setup" class="right" src="https://user-images.githubusercontent.com/8429800/124636013-ed906780-de3c-11eb-894d-6e4004d41ffd.jpg" width=900 /><br>

<hr/>

*Table widget:*

Tables are default sorted by total (aggregate) number of chosen metrics falling outside of the user-defined thresholds highlighted in orange.

<img alt="Table_example" class="right" src="https://user-images.githubusercontent.com/8429800/124678564-a5426b00-de77-11eb-8294-9c97a90813e7.jpg" width=900 /><br>


<hr/>

*Timeline widget:*

Hover over any data point to display the exact value.  Thresholds are easily set and for now are just in and out of thresholds using two colors.  Note: developers have adding a gradational color scale on their [to-do list](https://github.com/pnsn/squac/issues).


<img alt="Dashboard_timeline" class="right" src="https://user-images.githubusercontent.com/8429800/124663898-8d5eed00-de5f-11eb-94df-3c3c1002701a.jpg" width=900 /><br>

<hr/>

*Time series widget:*

Hovering the mouse over the plot will highlight specific data points.  Users can adjust the y-axis values in the widget.  Be careful, it's easy to request too much raw data for this widget; using daily archives are often more appropriate.

<img alt="Dashboard_timeline" class="right" src="https://user-images.githubusercontent.com/8429800/124680019-63ff8a80-de7a-11eb-92ff-2f88e71fce91.jpg" width=900 /><br>

<hr/>

*Map widget:*

The Maps currently only show three colors: within threshold, out of threshold, and N/A.  Note: developers have adding a gradational color scale on their [to-do list](https://github.com/pnsn/squac/issues).

<img alt="Dashboard_timeline" class="right" src="https://user-images.githubusercontent.com/8429800/124680273-e6884a00-de7a-11eb-95b5-a1f8fac98cb0.jpg" width=250 /><br>

<hr/>

*Raw data vs archives* **(important for speed)**:

Displaying more than a few hundred/thousand measurements within a widget can make it slow, e.g. hourly_max for one week for 100 channels = 24 x 7 x 100 = 16,800 measurements/rows in the database to query/data points to display.  Using daily/monthly archives is always best when possible.  

<img alt="Dashboard_archives" class="right" src="https://user-images.githubusercontent.com/8429800/124638619-04848900-de40-11eb-8125-020f626939e1.jpg" width=250 /><br>





