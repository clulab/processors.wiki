# Introduction

This page describes our event extraction (EE) framework, called ODIN (from Open Domain INformer). 

Rule-base information extraction (IE) has long enjoyed wide adoption throughout industry, though it has remained largely ignored in academia, in favor of machine learning (ML) methods ([Chiticariu et al., 2013](http://www.aclweb.org/anthology/D13-1079)). However, rule-based systems have several advantages over pure ML systems, including: (a) the rules are interpretable and thus suitable for rapid development and/or domain transfer; and (b) humans and machines can contribute to the same model. Why then have such systems failed to hold the attention of the academic community? One argument raised by Chiticariu et al. is that, despite notable previous efforts (Appelt and Onyshkevych, 1998; Levy and Andrew, 2006; Hunter et al., 2008; Cunningham et al., 2011; Chang and Manning, 2014), there is not a standard language for this task, or a “standard way to express rules”, which raises the entry cost for new rule-based systems.

ODIN aims to address these issues with a new language and framework. We follow the simplicity principles promoted by other natural language processing toolkits, such as Stanford’s CoreNLP, which aim to “avoid over-design”, “do one thing well”, and have a user “up and running in ten minutes or less” ([Manning et al., 2014](http://nlp.stanford.edu/pubs/StanfordCoreNlp2014.pdf)). In particular, our approach is:

**Simple**: Taking advantage of a syntactic dependency representation ([de Marneffe and Manning, 2008](http://nlp.stanford.edu/pubs/dependencies-coling08.pdf)), our EE language has a simple, declarative syntax for _n_-ary events, which captures event predicates (or triggers) with lexical and morphological constraints, and event arguments with (generally) simple syntactic patterns and semantic constraints.

**Powerful**: Despite its simplicity, our EE framework can capture complex constructs when necessary, such as: (a) recursive events, i.e., events that take other events as arguments; (b) complex regular expressions for the argument syntactic patterns: we have extended a standard regular expression language to allow matching patterns over directed graphs, e.g., new `<` and `>` operators capture specific traversal direction; and (c) optional arguments and multiple arguments with the same name.

**Robust**: To recover from unavoidable syntactic errors, syntactic patterns can be can be freely mixed with surface, token-based patterns, using a language inspired by the [Allen Institute of Artificial Intelligence’s Tagger](https://github.com/allenai/taggers). These patterns match against information extracted by any of our `Processors`, namely a token’s part of speech, unnormalized or lemmatized form, named entity label, and the immediate incoming and outgoing edges in the syntactic graph. 

**Fast**: Our EE runtime is fast because our rules use trigger patterns, which generally use shallow lexico-morphological constraints, as starting points. Only when event triggers are detected, the matching of the more complex syntactic patterns for arguments is attempted. This guarantees quick executions. For example, in the real-world domain discussed below, ODIN processes 60 sentences/second on average (after the initial text processing pipeline) on a laptop with an i7 CPU and 16GB of RAM.

# A Toy Domain

Please see this class for an example of a toy (yet complete!) domain: [`edu.arizona.sista.odin.domains.toydomain.ToyDomainExample`](https://github.com/sistanlp/processors/tree/master/src/main/scala/edu/arizona/sista/odin/domains/toydomain/ToyDomainExample.scala)

# A Real-world Domain

**Note**: This domain is stored in the `dryrun2015` tag. It is no longer available in the master branch!

The first real-world domain where we used ODIN was a biomedical domain, part of DARPA's [Big Mechanism program](http://www.darpa.mil/Our_Work/I2O/Programs/Big_Mechanism.aspx). For this domain, we created a grammar that captures 10 different biochemical events, with an average of 11 rules per event type. 

All the rules used for this grammar are stored in [this directory](https://github.com/sistanlp/processors/tree/dryrun2015/src/main/resources/edu/arizona/sista/odin/domains/bigmechanism/dryrun2015). The corresponding action code, i.e., what happens when a pattern matches, is in [this class](https://github.com/sistanlp/processors/tree/dryrun2015/src/main/scala/edu/arizona/sista/odin/domains/bigmechanism/dryrun2015/DarpaActions.scala).  (Yes, we are very aware that the code for actions is unnecessarily convoluted for now... We will fix this in the next ODIN release.) More importantly, we wrote a simple wrapper code that runs this domain on free text. The command line to run on a file containing free text is:

  ```
  $ sbt 'run-main edu.arizona.sista.odin.domains.bigmechanism.dryrun2015.DARPAoutput input_file_with_text.txt output_file_with_extracted_events.csv'
  ```

where the output file lists the extracted events (one per line). For each event, we report the number of times we have seen it in the input text, a pseudo-code representation of the event (formal BioPAX output coming soon!), and a concatenation of all sentences from which we extracted a mention of this event. 

Try the above command line on this file ([`sample.txt`](https://github.com/sistanlp/processors/tree/dryrun2015/src/main/resources/edu/arizona/sista/odin/domains/bigmechanism/example/sample.txt)) for a quick test drive of ODIN!
The above command should produce an output file with two different `Binding` events.

Most biomedical research publications are stored in [PubMed](http://www.ncbi.nlm.nih.gov/pubmed) in XML format. We are also releasing [our script](https://github.com/sistanlp/processors/tree/dryrun2015/src/main/scripts/nxml_to_sections.sh) that converts this XML format to plain text, and concantenates only the abstract and the body (i.e., no references!) into a single text file. This script uses [nxml2txt](https://github.com/spyysalo/nxml2txt), so please install this software first. 

To use our script to convert a PubMed XML paper to plain text, please use this command line:

  ```
  $ ./src/main/scripts/nxml_to_sections.sh <absolute_path_to_input_file.nxml> <output_directory>
  ```

The above command produces an output file with the same prefix as the original `.nxml` file, but with the `.txt` extension. 

**Note**: this effort is very much work in progress. If you are using it, please help us make it better! Please report bugs, suggestions for better rules, etc.

# The ODIN Language

See [these slides](http://surdeanu.info/mihai/talks/ODINintro.pdf) for a gentle introduction to the ODIN language with a few examples.

Please see [this page](https://github.com/sistanlp/processors/wiki/ODIN-Language) for the specification of the ODIN language.

# Upcoming Changes

The next release of ODIN, which is scheduled to be released before the end of April, will include the following important changes:

* ODIN will output the extracted events in both the BioPAX and Brat formats, which will simplify the integration with other software.

# ODIN Authors

* Marco Valenzuela
* Gustave Hahn-Powell
* Mihai Surdeanu