## Installing Go
You will want to ensure that you first install Git and Mercurial, then:
* Install Go 1.0.2 from source: you can use this document as reference [http://golang.org/doc/install/source]
(http://golang.org/doc/install/source)
* Ensure that your GOPATH and GOROOT environment variables are set properly, the previously listed doc goes into more detail of what these are
* Ensure that $GOROOT/bin and $GOPATH/bin are in your PATH

## Installing Doozer
#####Download doozer, doozerd, and it's dependencies
<pre>
go get code.google.com/p/goprotobuf/proto
go get github.com/kr/pretty
go get github.com/4ad/doozer
go get github.com/4ad/doozerd
</pre>

##### Install doozer and doozerd
<pre>
go install github.com/4ad/doozer
go install github.com/4ad/doozerd
</pre>

## Install MongoDB
Although not currently a hard dependency, if you want logging to MongoDB functionality you will need to install it. [http://www.mongodb.org](http://www.mongodb.org)

You'll want to create a capped collection for your log database.

## Installing Skynet & Dependencies
##### Download Skynet and it's dependencies
<pre>
go get github.com/kballard/go-shellquote
go get github.com/sbinet/liner
go get github.com/bketelsen/skynet
go get labix.org/v2/mgo/bson
</pre>

##### Optionally install Skynet binaries to your GOPATH
This will allow you to just run the commands without having to specify their paths

<pre>
go install github.com/bketelsen/skynet/cmd/sky
go install github.com/bketelsen/skynet/cmd/skydaemon
go install github.com/bketelsen/skynet/cmd/dashboard
</pre>