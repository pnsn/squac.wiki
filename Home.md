
[SSA 2023 oral presentation slidedeck](https://seismo.ess.washington.edu/ahutko/SSA_2023_Ulberg_SQUAC.pptx)

__SQUAC__ Seismic Quality Assessment Console is built from:

[__squac__](https://github.com/pnsn/squac/wiki) the web app with dashboards and alarms.  [squac.pnsn.org](https://squac.pnsn.org)  
[__squacapi__](https://github.com/pnsn/squacapi/wiki) an API for interacting with the backend database of billions of measurements from dozens of metrics on thousands of channels.  [squacapi.pnsn.org](https://squacapi.pnsn.org)    
[__squacapi_client__](https://github.com/pnsn/squacapi_client/wiki) the user friendly python client that makes reading from/writing to the squac database easy.  Great for data mining.

Request an account & questions: squac-help@uw.edu

# squac  ([squac.pnsn.org](https://squac.pnsn.org))

[Quick start guide](#quick_start_guide)\
[FAQ](#faq)\
[Organizations and User Roles](#organizations_and_user_roles)\
[Channel groups](#channel_groups)\
[Metrics](#metrics)\
[Monitors](#monitors)\
[Dashboards](#dashboards)

### <a id="quick_start_guide"></a> Quick start guide
After you've emailed [squac-help@uw.edu](mailto:squac-help@uw.edu), you'll be assigned to an organization, e.g. your university or network which will have an admin who can add other users.  Then you'll want to set up channel groups if some from your org don't already meet your needs, then dashboards and/or monitors.

### <a id="faq"></a> FAQ
<em>Who calculates all the measurements?</em><br>
Uploading to SQUAC is user/source agnostic.  Many waveform-based measurements are calculated at PNSN on roughly 20 CPUs.  Latency and gap info are calculated and uploaded at the different ShakeAlert data centers and at PNSN.  Some metrics, e.g. counts of EPIC triggers, are uploaded from other institutions.

<em>What metrics are on what channels?</em><br>
Most waveform based metrics are calculated for most channels currently in SQUAC (mostly ANSS channels).  Some externally contributed metrics are specific to ShakeAlert channels, e.g. trigger counts.  Latency and gap info vary by institution where sniffing and uploading codes have been set up.

<em>How often are measurements calculated and how soon are they available in SQUAC?</em><br>
Most waveform based metrics are calculated hourly and uploaded about 2-3 hours behind real-time.  Latency and gap info mostly have a 10-minute granularity and are uploaded about 20-30 minutes behind real time.  Externally contributed measurements have variable delay from real-time.<br>
The granularity of metrics can be whatever the contributor of the metric defines.

<em>How often are monitors checked?</em><br>
Every hour at around 5 minutes past the hour.  If the "daily digest" option is selected, those get checked a few minutes past UTC hour 00.

### <a id="organizations_and_user_roles"></a> Organizations and User Roles

<img alt="Squac_navigation_bar" class="right" src="https://user-images.githubusercontent.com/8429800/124325722-0269b400-db3a-11eb-8370-3aec7ec38840.jpg" width=700 />
<br>

[squac.pnsn.org/organizations](https://squac.pnsn.org/organizations) can be navigated to via the orange circle at the top right.  If you've been invited to use squac, check to see if there's an organization you'd fit into and then email that org's admin who can give you a user account and assign you a role.  If you'll need your own organization, email squac-help@uw.edu.
<br>
User roles are additive:<br>
**Viewer** - can see all resources that are public, within their organization, and their own.<br>
**Reporter** - can create dashboards, channel groups, and monitors.<br>
**Contributor**- can add metrics and measurements.<br>
**Organization Admin**- can add users and assign roles.<br>


### <a id="channel_groups"></a> Channel groups
Measurements are applied at the channel level in SQUAC.  To create a channel group, select channels and click "add to included".<br>

<em>Visibility </em> is defaulted to just the user (Private).  Organization and Public are other options.<br>

<em>Regular expressions</em> are allowed for channels in the search, e.g. [E,H]?Z, ??Z, CC|UO|UW, ^Q<br>

<em>Automatic daily updating:</em> Click "add to rules" if you want your channel group to be updated daily using the selection criteria.<br>

<em>Exclude list:</em> Create an exclude list the same as include.<br>

<em>Map selection:</em> click icon in the top-right corner of map.<br>

<em>Add channels from .csv file:</em> Example (net, sta, cha, loc): <br>
UW, ALKI, HNZ, -- <br>
IU, ANMO, HNZ, 20 <br>
<br>
<img alt="SQUACChanGroups" class="right" src="https://github.com/pnsn/squac/assets/8429800/c9a15f53-fb10-4abe-b076-78195977b1c6.jpg" width=700 />


### <a id="metrics"></a> Metrics
<img alt="Squac_navigation_bar" class="right" src="https://user-images.githubusercontent.com/8429800/124330381-24ffcb00-db42-11eb-8872-2871c892a3f7.jpg" width=700 />
<br><br>

On the [metrics](https://squac.pnsn.org/metrics) page, users can find overviews of all metrics.  The link under **Info** points to more detailed descriptions.  Metrics can be edited and added here.  Sample rates are in seconds.

[List of metrics](https://github.com/pnsn/station_metrics/blob/master/station_metrics.md) as of Nov 2021, externally contributed metrics not included.

### <a id="monitors"></a> Monitors

Monitors allow users to be notified when the measurements for metrics fall outside of prescribed ranges, or when measurements are missing.

<img alt="Squac_navigation_bar" class="right" src="https://user-images.githubusercontent.com/8429800/164627593-a1e72dd6-e25d-45ff-8b19-a63c7d31b5cc.jpg" width=1100 />
<br><br>

Monitors have three levels that can be set by navigating to [notifications settings](https://squac.pnsn.org/user/notifications) via the user panel (orange circle in upper right).  There users can set the action for each level as well as email recipients.  Each level can have an email sent out to just the user or multiple users, or no email at all and **_In Alarm_** is displayed on the [monitors](https://squac.pnsn.org/monitors) page.  Notifications happen when a monitor goes from being not in alarm to being in alarm and gets reset when it goes back to being not in alarm.  So for example, if a station goes down for a week and a monitor is set up to look over the last hour, email gets sent out only once.  Monitors can report on the (count, sum, avg, min, max) of measurements over the designated time window.  They can be set up to be greater than, less than, or within a band.  The "inclusive" checkmark allows users to toggle between being in alarm when the values are within the band (inclusive) or outside of the band (not inclusive).  

Monitors use measurement starttimes and are run every hour at 5 min past the hour querying at minute 0.  So if you want to poll a metric with hourly granularity "over the last 2 hours", at 4:05 it will query measurements with starttimes between 2:00 and 4:00, i.e. measurements with starttimes = 2:00 and 3:00 (assuming the hourly metric uses starttime=??:00:00).

**Examples of setting up monitors:**

*Top*: Set up your alarm.
<br>

*Bottom*: Add additional notifications.  Default notification of no email will just display alarm status on the Monitors webpage. <br>

<img alt="Squac_monitors_setup" class="right" src="https://user-images.githubusercontent.com/8429800/164645235-8f4ce35b-83b1-4541-af4e-9c43f2c2db41.jpg" width=700 />
<br><br>

*Example email message:*

<img alt="Squac_monitors_setup" class="right" src="https://user-images.githubusercontent.com/8429800/164647225-b4b62a94-320e-437b-be3b-396e46bc702b.jpg" width=500 />
<br><br>

### <a id="dashboards"></a> Dashboards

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





