The hierarchy of Processor classes is described here, including those from other related projects.  This is organized as a class hierarchy, but it also describes which processors contain other ones and forward some calls to their delegates.

* Processor (trait, object org.clulab.processors) - starts with something, no shared base class
  * ShallowNLPProcessor (class, object org.clulab.processors.shallownlp) - performs only shallow analysis
    * CoreNLPProcessor (class, object org.clulab.processors.corenlp) - ?
      * BioNLPProcessor (class org.clulab.processors.bionlp) - customizes for biomedical texts
    * FastNLPProcessor (class, object org.clulab.processors.fastnlp) - adds dependency parser
      * FastNLPProcessorWithSemanticRoles (class org.clulab.processors.fastnlp) - provides semantic roles with internal CluProcessor
        * EidosEnglishProcessor (class org.clulab.wm.eidos) - adds EidosProcessor to superclass
        * EidosCluProcessor (class org.clulab.wm.eidos) - adds EidosProcessor, SentencesExtractor, and LanguageSpecific to superclass
      * FastBioNLPProcessor (class org.clulab.processors.bionlp) - customizes for biomedical texts
  * CluProcessor (class, object org.clulab.processors.clu) - uses only tools with Apache license
    * CluCoreProcessor (class, object org.clulab.processors.clucore) - merges CLU NER with the NumericEntityRecognizer
    * SpanishCluProcessor (class org.clulab.processors.clu) - supports Spanish
      * EidosSpanishProcessor (class org.clulab.wm.eidos) - adds EidosProcessor trait to superclass
    * PortugueseCluProcessor (class org.clulab.processors.clu) - supports Portuguese
      * EidosCluProcessor (class org.clulab.wm.eidos) - adds EidosProcessor trait to superclass
  * EidosProcessor (trait org.clulab.wm.eidoscommon) - describes Processors used in Eidos
