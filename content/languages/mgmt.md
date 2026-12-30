title=mgmt
tags=language, distribution
summary=An open source automation tool that models infrastructure as code so mgmt can run it autonomously.
~~~~~~

[Website](https://mgmtconfig.com/) | [Source](https://github.com/purpleidea/mgmt/) | [Guide](https://mgmtconfig.com/docs/guide/) | [Language](https://github.com/purpleidea/mgmt/blob/master/docs/language-guide.md) | Reference: [Resource](https://mgmtconfig.com/docs/resources/) [Function](https://mgmtconfig.com/docs/functions/)

## Presentations

* [A small, FRP DSL for distributed systems (FOSDEM 2020)](https://archive.fosdem.org/2020/schedule/event/mgmtconfigmore/): Mgmt is a next gen config management tool that takes a fresh look at existing automation problems. The tool has two main parts: the engine, and the language. This presentation will have a large number of demos of the language. The language is a minimalistic, functional, reactive DSL. It was designed to both constrain the user with safe types, and no core looping constructs, but also to empower the user to build powerful real-time distributed systems. This year we will expand on last years talk by showing more of the core language features like classes, functions, closures and more! Finally we'll talk about some of the future designs we're planning and make it easy for new users to get involved and help shape the project.

## [About](https://github.com/purpleidea/mgmt/#about)

`Mgmt` is a real-time automation tool. It is familiar to existing configuration management software, but is drastically more powerful as it can allow you to build real-time, closed-loop feedback systems, in a very safe way, and with a surprisingly small amount of our `mcl` code. For example, the following code will ensure that your file server is set to read-only when it's Friday.

```
import "datetime"
$is_friday = datetime.weekday(datetime.now()) == "friday"
file "/srv/files/" {
	state => $const.res.file.state.exists,
	mode => if $is_friday { # this updates the mode, the instant it changes!
		"0550"
	} else {
		"0770"
	},
}
```

It can run continuously, intermittently, or on-demand, and in the first case, it will guarantee that your system is always in the desired state for that instant! In this mode it can run as a decentralized cluster of agents across your network, each exchanging information with the others in real-time, to respond to your changing needs. For example, if you want to ensure that some resource runs on a maximum of two hosts in your cluster, you can specify that quite easily:

```
import "sys"
import "world"

# we'll set a few scheduling options, and request each node be scheduled:
schedule "mygroup42" {
	strategy => "rr",
	max => 2,
	ttl => 10,
}

# read the (changing) scheduled result stream:
$set = world.schedule("mygroup42")

if sys.hostname() in $set {
	# use your imagination to put something more interesting right here...
	print "i got scheduled" {} # this will run on the chosen machines
}
```

As you add and remove hosts from the cluster, the real-time `schedule` function will dynamically elect up to two hosts from the available pool. These specific functions aren't intrinsic to the core design, and new ones can be easily added.

