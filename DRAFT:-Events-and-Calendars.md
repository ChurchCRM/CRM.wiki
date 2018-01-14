# Calendars
ChurchCRM supports multiple "Calendars."  Each calendar is a collection of "pinned" events.

Calendars may be accessed within a logged-in session via the Calendars menu.

## Calendar Sharing
Additionally, calendars may be shared using a public link.   The public link is a randomized token that will be accessible to anyone who has the link;  no password is required, so be sure to share the link appropriately.  The token code may be regenerated at any point in time, thereby revoking the previous link.

To share a calendar:
1) Navigate to the calendar you wish to share
2) "Toggle" the "Share Calendar" slider.  
2a) After toggling "on" the slider, three URLs will appear below the slider.

* The ```/``` URL may be shared for web browser views of the calendar - this is a standard HTML page.
* The ```/ics``` URL may be used for subscribing with Google Calendar, Microsoft Outlook, or Apple devices
* The ```/json``` URL may be used for embedding the calendar in your own web application (WordPress, Joomla, or other CMS) 

# Events

Events exists as a stand-alone entity.  An event is not owned by any single person or calendar, but rather, events are *pinned* to various calendars.  This allows one event to be represented on a variety of specific calendars. 

### Examples
Consider A small group that meets at a church building who wants meetings to be published on a sub-page of the public webpage.   A single event could be created for the meeting.  This event should be pinned on a "Small Group" calendar, and on the "Building Use" calendar.  
*  The "Small group" calendar may be displayed on the public website via the JSON URL
*  The "Building Use" calendar may be linked to the cleaning staff's personal Gmail Calendar via the ICS Subscription URL
Only one event is created and it's represented on the various calendars to which it pertains.

##  Pinning an event
To pin an event, first create or edit an existing event.
After filling out the required demographic fields, use the multi-select boxes to select the calendars onto which the event should be pinned.