Prepare a UNIX environment
==========================
Prepare a UNIX or UNIX-like environment. 'sort' is necessary, but 'sort' should be available to any UNIX or UNIX-like environment.

Install Ruby
============
Install Ruby. Some UNIX or UNIX-like environment has ruby by default. 

Install proj, geos, and libffi
==============================
This depends on your UNIX or UNIX-like environment. In the case of OS X + homebrew:
```
$ brew install proj geos libffi
==> Downloading https://homebrew.bintray.com/bottles/proj-4.9.1.yosemite.bottle.
######################################################################## 100.0%
==> Pouring proj-4.9.1.yosemite.bottle.tar.gz
🍺  /usr/local/Cellar/proj/4.9.1: 51 files, 6.0M
==> Downloading https://homebrew.bintray.com/bottles/geos-3.4.2.yosemite.bottle.
######################################################################## 100.0%
==> Pouring geos-3.4.2.yosemite.bottle.1.tar.gz
🍺  /usr/local/Cellar/geos/3.4.2: 385 files, 8.5M
==> Downloading https://homebrew.bintray.com/bottles/libffi-3.0.13.yosemite.bott
######################################################################## 100.0%
==> Pouring libffi-3.0.13.yosemite.bottle.tar.gz
==> Caveats
This formula is keg-only, which means it was not symlinked into /usr/local.

Mac OS X already provides this software and installing another version in
parallel can cause all kinds of trouble.

Some formulae require a newer version of libffi.

Generally there are no consequences of this for you. If you build your
own software and it requires this formula, you'll need to add to your
build variables:

    LDFLAGS:  -L/usr/local/opt/libffi/lib

==> Summary
🍺  /usr/local/Cellar/libffi/3.0.13: 14 files, 412K
```
Please see [https://github.com/dryade/georuby-ext](https://github.com/dryade/georuby-ext) if you get into trouble at this step.

Install georuby-ext and rgeo for Ruby
=====================================
NEED UPDATE BECAUSE WE MIGRATED FROM georuby-ext TO rgeo-shapefile / rgeo-geojson.

It should look like this:
```
$ gem install georuby-ext
Fetching: georuby-2.5.2.gem (100%)
Successfully installed georuby-2.5.2
Fetching: fastercsv-1.5.5.gem (100%)
Successfully installed fastercsv-1.5.5
Fetching: dbf-2.0.10.gem (100%)
Successfully installed dbf-2.0.10
Fetching: multi_json-1.11.2.gem (100%)
Successfully installed multi_json-1.11.2
Fetching: geokit-1.6.7.gem (100%)
Successfully installed geokit-1.6.7
Fetching: rgeo-0.3.20.gem (100%)
Building native extensions.  This could take a while...
Successfully installed rgeo-0.3.20
Fetching: ffi-1.9.10.gem (100%)
Building native extensions.  This could take a while...
Successfully installed ffi-1.9.10
Fetching: ffi-geos-1.0.0.gem (100%)
Successfully installed ffi-geos-1.0.0
Fetching: dr-ffi-proj4-0.0.3.gem (100%)
Successfully installed dr-ffi-proj4-0.0.3
Fetching: i18n-0.7.0.gem (100%)
Successfully installed i18n-0.7.0
Fetching: thread_safe-0.3.5.gem (100%)
Successfully installed thread_safe-0.3.5
Fetching: tzinfo-1.2.2.gem (100%)
Successfully installed tzinfo-1.2.2
Fetching: minitest-5.7.0.gem (100%)
Successfully installed minitest-5.7.0
Fetching: activesupport-4.2.3.gem (100%)
Successfully installed activesupport-4.2.3
Fetching: georuby-ext-0.0.5.gem (100%)
Successfully installed georuby-ext-0.0.5
15 gems installed
```

Check if everything is OK (optional)
====================================
NEED UPDATE BECAUSE WE MIGRATED FROM georuby-ext TO rgeo-shapefile / rgeo-geojson.

```
$ irb
irb(main):001:0> require 'georuby'
=> true
irb(main):002:0> GeoRuby::SimpleFeatures
=> GeoRuby::SimpleFeatures
irb(main):003:0> quit
```

[And you're done.](https://www.youtube.com/watch?v=erUZQ9GK0sE)