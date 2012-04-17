Before using DCell you'll need to [[join a cluster|Configuration]].

You can obtain the DCell::Node object representing the local node by calling DCell.me:

```ruby
>> DCell.start
 => #<Celluloid::Supervisor(DCell::Application):0xed6>
>> DCell.me
 => #<DCell::Node[cryptosphere.local] @addr="tcp://127.0.0.1:7777">
```

DCell::Node objects are the entry point for locating actors on the system.
DCell.me returns the local node. Other nodes can be obtained by their
node IDs:

```ruby
>> node = DCell::Node["cryptosphere.local"]
 => #<DCell::Node[cryptosphere.local] @addr="tcp://127.0.0.1:7777">
```

DCell::Node.all returns all connected nodes in the cluster:

```ruby
>> DCell::Node.all
 => [#<DCell::Node[test_node] @addr="tcp://127.0.0.1:21264">, #<DCell::Node[cryptosphere.local] @addr="tcp://127.0.0.1:7777">]
```

DCell::Node is a Ruby Enumerable. You can iterate across all nodes with
DCell::Node.each.

Once you've obtained a node, you can look up services it exports and call them
just like you'd invoke methods on any other Ruby object:

```ruby
>> node = DCell::Node["cryptosphere.local"]
 => #<DCell::Node[cryptosphere.local] @addr="tcp://127.0.0.1:7777">
>> time_server = node[:time_server]
 => #<Celluloid::Actor(TimeServer:0xee8)>
>> time_server.time
 => "The time is: 2011-11-10 20:23:47 -0800"
```

You can also find all available services on a node with DCell::Node#all:

```ruby
>> node = DCell::Node["cryptosphere.local"]
 => #<DCell::Node[cryptosphere.local] @addr="tcp://127.0.0.1:7777">
>> node.all
 => [:time_server]
```
