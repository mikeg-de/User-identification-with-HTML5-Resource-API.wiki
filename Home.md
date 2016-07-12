Assuming internal traffic has to access a specific login page a distinct resource or it’s connection information (either DNS or even SSL) should cached. By catching this resource and checking it's timing metrics through the HTML5 Resource Timing API it could be verified if a user has visited this site. Checking is limited by the caching settings.

Here is an example resource: https://www.facebook.com/rsrc.php/v2/yx/r/krVStNVwu9p.png

Features
* Appends a resource to the DOM
* Check it’s timing metrics
* Pushed an event in the Google Tag Manager data layer

Upcoming
* Usage modes debug with console logs, verification with events and production with user ID
* setting a user ID
* feature check to prevent JS-errors (http://caniuse.com/#feat=resource-timing)

Notes
* A distinct resource must be know and set
* This resource must have the timing-allow-origin response header set (https://www.w3.org/TR/resource-timing/#timing-allow-origin)
* GTM firing rule required to check session cookie to prevent double
checks
* console logs are currently used for verification