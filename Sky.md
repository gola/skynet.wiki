
The "sky" command is a management gateway into the skynet cluster. It will allow you to probe the network and look for services/versions, hosts, regions etc in your cluster, as well as run administration commands to operate on instances that match the criteria.

### Command line
The sky command is targeted towards the system administrator who needs to write shell scripts to interact with the cluster. The premise is that it will except any of the listed commands and will default to the whole cluster, and you can supply flags to filter down your command to target a subset of the cluster. Each command lists the command line flags it accepts.

#### Usage
<pre>
Usage: sky [options] command &lt;arguments&gt;

Commands:

	cli: Interactive shell for executing commands against skynet cluster
	hosts: List all hosts available that meet the specified criteria
		-service - limit results to hosts running the specified service
		-version - limit results to hosts running the specified version of the service (-service required)
		-region - limit results to hosts in the specified region
	instances: List all instances available that meet the specified criteria
		-service - limit results to instances of the specified service
		-version - limit results to instances of the specified version of service
		-region - limit results to instances in the specified region
		-host - limit results to instances on the specified host
		-port - limit results to instances on the specified port
		-registered - (true, false) limit results to instances that are registered (accepting requests)
	regions: List all regions available that meet the specified criteria
	services: List all services available that meet the specified criteria
		-host - limit results to the specified host
		-port - limit results to the specified port
		-region - limit results to hosts in the specified region
		-region - limit results to hosts in the specified region
	versions: List all services available that meet the specified criteria
		-service - service name (required)
		-host - limit results to the specified host
		-port - limit results to the specified port
		-region - limit results to hosts in the specified region
	topology: Print detailed heirarchy of regions/hosts/services/versions/instances
		-service - limit results to instances of the specified service
		-version - limit results to instances of the specified version of service
		-region - limit results to instances in the specified region
		-host - limit results to instances on the specified host
		-port - limit results to the specified port
    deploy: deploy new instances to cluster (deploy &lt;service path&gt; &lt;args&gt;)
		-region - deploy only to the specified region
		-host - deploy to the specified host
	stop: Stop all instances available that meet the specified criteria
		-service - limit command to instances of the specified service
		-version - limit command to instances of the specified version of service
		-region - limit command to instances in the specified region
		-host - limit command to instances on the specified host
		-port - limit command to instances on the specified port
		-registered - (true, false) limit command to instances that are registered (accepting requests)
	register: Register all instances available that meet the specified criteria
		-service - limit command to instances of the specified service
		-version - limit command to instances of the specified version of service
		-region - limit command to instances in the specified region
		-host - limit command to instances on the specified host
		-port - limit command to instances on the specified port
		-registered - (true, false) limit command to instances that are registered (accepting requests)
	unregister: Unregister all instances available that meet the specified criteria
		-service - limit command to instances of the specified service
		-version - limit command to instances of the specified version of service
		-region - limit command to instances in the specified region
		-host - limit command to instances on the specified host
		-port - limit command to instances on the specified port
		-registered - (true, false) limit command to instances that are registered (accepting requests)
</pre>

#### Examples

###### List all known services
<pre>
sky services
</pre>

###### List all known hosts running a given service
<pre>
sky --service=MyService hosts
</pre>

###### Stop all instances running a specific service at a specific version
<pre>
sky --service=MyService --version=1 stop
</pre>

###### Unregister all instances running a specific service at a specific version, in a targeted region
<pre>
sky --service=MyService --version=1 --region=Tampa unregister
</pre>

###### Deploy a new instance of the specified service to ever host in the supplied region
<pre>
sky --region=Tampa deploy github.com/bketelsen/skynet/examples/service
</pre>

### Interactive Shell
Another option is to use the interactive shell "<b>sky cli</b>". Which will open a shell you can interact with. With history, and tab completion of commands, as well as hosts, regions, services, and versions already known to the skynet cluster.

The sky command allows you to set filters, which will apply to any future commands you run, until the filter is changed or reset. If you ever feel like you're not getting the correct results back, check your filters.
<pre>
> filters
Region: Tampa
Host: 
Service: MyService
Version: 
Registered: 
</pre>

You can reset all your filters by typing the command

<pre>
> reset
</pre>

or a specific filter

<pre>
> reset region
</pre>

One thing to keep in mind, if you try to run something along the lines of deploy, and it prompts with 0 instances, you might want to check things like your service and version filters, as it finds hosts that are already running these things.

#### Examples
###### Deploy instance to a specific host
<pre>
> host 192.168.126.101
Host: 192.168.126.101
> deploy github.com/bketelsen/skynet/examples/service
Service will be deployed to 1 hosts, Are you sure? (Y/N) > y
skynet: 2012/09/13 10:25:06 {"*skynet.ClientConfig":{"IdleConnectionsToInstance":1,"MaxConnectionsToInstance":1,"IdleTimeout":0},"Time":"2012-09-13T10:25:06.667416-04:00"}
skynet: 2012/09/13 10:25:06 Connected to doozer at 192.168.126.101:8046
deploying github.com/bketelsen/skynet/examples/service 
skynet: 2012/09/13 10:25:06 Discovered new doozer AQG6QMA7PTE2CV3G at 192.168.126.101:8046
skynet: 2012/09/13 10:25:06 Discovered service "SkynetDaemon" at 192.168.126.101:9000
Deployed service with UUID 47e39d63-6595-4a22-bc1d-84c145d77a34.
> 
</pre>

#### Usage
<pre>
[cli]
Skynet Interactive Shell
> help

Commands:
	deploy: Deploy new instances to cluster, will deploy to all hosts matching current filters (deploy <service path> <args>)
	hosts: List all hosts available that meet the specified criteria
	instances: List all instances available that meet the specified criteria
	regions: List all regions available that meet the specified criteria
	register: Registers all instances that match the current filters
	unregister: Unregisters all instances that match the current filters
	stop: Stops all instances that match the current filters
	services: List all services available that meet the specified criteria
	versions: List all services available that meet the specified criteria
	topology: Print detailed heirarchy of regions/hosts/services/versions/instances

Filters:
	filters - list current filters
	reset <filter> - reset all filters or specified filter
	region <region> - Set region filter, all commands will be scoped to this region until reset
	service <service> - Set service filter, all commands will be scoped to this service until reset
	version <version> - Set version filter, all commands will be scoped to this version until reset
	host <host> - Set host filter, all commands will be scoped to this host until reset
	port <port> - Set port filter, all commands will be scoped to this port until reset

> 
</pre>