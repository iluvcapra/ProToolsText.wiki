# Features

* XML Output
* Printable reports
  * Using NSView
  * ..or XSL-FO 

# Implementation

* Add fields to `PTEntityParser.SessionEntity`.
* Add fields to `PTEntityParser.TrackEntity` -- plugins, track state.
* Parse plugin entities.
* Parse file and region list.
* Parse times in text exports into something that's at least uniformly comparable (preferably `CMTime`).