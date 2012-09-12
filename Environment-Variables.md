
Here is a list of environmental variables that are inspected by Skynet.

##Doozer
####SKYNET\_DZHOST
Where skylib will look for a doozer instance. This list is colon-separated; multiple doozerd instance can be specified.
######Example
<pre>
SKYNET_DZHOST=localhost:8046
</pre>

	
####SKYNET\_DZNSHOST
The host of a DZNS instance
######Example
<pre>
SKYNET_DZNSHOST=localhost:8046
</pre>

####SKYNET\_DZDISCOVER
Automatically discover new doozerd instances to connect to.
######Example
<pre>
SKYNET_DZDISCOVER=true
</pre>

##Services
####SKYNET\_BIND\_IP
IP Address for skynet services to bind to
######Example
<pre>
SKYNET_BIND_IP=127.0.0.1
</pre>

####SKYNET\_MIN\_PORT
The start of port range for skynet services to use
######Example
<pre>
SKYNET_MIN_PORT=9000
</pre>

####SKYNET\_MAX\_PORT
The end of port range for skynet services to use
######Example
<pre>
SKYNET_MAX_PORT=9999
</pre>

####SKYNET\_REGION
The service's self-reported region.
######Example
<pre>
SKYNET_REGION=unknown
</pre>

##MongoDB
####SKYNET\_MGOSERVER
The address of mongodb for logging
######Example
<pre>
SKYNET_MGOSERVER=localhost:27017
</pre>

####SKYNET\_MGODB
The name of the logging mongo database
######Example
<pre>
SKYNET_MGODB=log
</pre>
