The `corenlp` sub-project now includes an Akka-based server which provides access to the processors implemented within the `org.clulab.corenlp.processors` package. By default, the server is configured to use the 'bionlp' processor (`BioNLPProcessor`) but may be configured to start any one of processors in the `corenlp` package:
* `BioNLPProcessor` (default)
* `ShallowNLPProcessor`
* `CoreNLPProcessor`
* `FastNLPProcessor`
* `FastBioNLPProcessor`
