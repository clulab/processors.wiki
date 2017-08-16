The `corenlp` sub-project now includes an Akka-based server which provides access to the processors implemented within the `org.clulab.corenlp.processors` package. By default, the server is configured to use the 'bionlp' processor (`BioNLPProcessor`) but may be configured to start any one of processors in the `corenlp` package:

* `BioNLPProcessor` (default)
* `CoreNLPProcessor`
* `FastNLPProcessor`
* `FastBioNLPProcessor`
* `ShallowNLPProcessor`

## Configuration

Selection of the processor and settings for the chosen processor are configured in the `reference.conf` file found in the `corenlp/src/main/resources/directory`. All settings for the server, including the Akka settings, are grouped under the label `ProcessorCoreServer`. Settings specific to the choice of processor are grouped under `ProcessorCoreServer.server.processor` and include the following (bold indicates default setting):

* `type` - which processor the server should use. Must be one of: **`bio`**, `core`, `fast`, `fastbio`, or `shallow`.
* `internStrings` - whether to intern strings or not. `true` or **`false`**
* `maxSentenceLength` - skip sentences with more than N characters. Default **`100`**
* `removeFigTabReferences` - whether to remove figure table references before processing. **`true`** or `false`
* `removeBibReferences` - whether to remove bibliographic references before processing. **`true`** or `false`
* `useMalt` - whether to use the MALT parser. `true` or **`false`**
* `withChunks` - whether to compute and save chunk information. **`true`** or `false`
* `withContext` - whether to compute and save context information. **`true`** or `false`
* `withCRFNER` - whether to use the CRF for NER. **`true`** or `false`
* `withDiscourse` - whether to compute and save a discourse tree. **`"NO_DISCOURSE"`**, `"WITH_DISCOURSE"`, or `"JUST_EDUS"`
* `withRuleNER` - whether to use rule-based NER. **`true`** or `false`
