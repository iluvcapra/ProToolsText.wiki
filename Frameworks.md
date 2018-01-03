# `PKit`

`PKit.framework` provides an interface for parsing Pro Tools text file exports.

Classes:

* [`PTTextFileParser`](https://github.com/iluvcapra/ProToolsText/blob/a08adec957e40e45f4049e8abb3572c93d98b282/PKit/PTEntityParser.swift#L10) is an event-based parser that accepts a text file export and reports encountered entities to a delegate.

* [`PTEntityParser`](https://github.com/iluvcapra/ProToolsText/blob/a08adec957e40e45f4049e8abb3572c93d98b282/PKit/PTEntityParser.swift#L10) uses `PTTextFileParser` to read a text export into data structures.
* * `PTEntityParser.SessionEntity`
* * `PTEntityParser.MarkerEntity`
* * `PTEntityParser.TrackEntity`