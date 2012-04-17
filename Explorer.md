### NOTE: Not to be confused with Microsoft Internet Explorer ಠ_ಠ

DCell Explorer is an easy-to-use web interface for browsing DCell clusters. To launch DCell Explorer, run the following:

```ruby
require 'dcell/explorer'

DCell::Explorer.new("127.0.0.1", 8000)
```

DCell::Explorer is an actor and can also be launched under supervision:

```ruby
DCell::Explorer.supervise("127.0.0.1", 8000)
```

After launching DCell explorer, you should be able to browse to the selected host/port and see a similar web UI to the following:

![Screenshot](http://3.bp.blogspot.com/-cvqnsFE2cf8/T40BZVbWuzI/AAAAAAAAAhM/pi0tJG1xoDk/s640/Screen+Shot+2012-04-16+at+10.32.28+PM.png)