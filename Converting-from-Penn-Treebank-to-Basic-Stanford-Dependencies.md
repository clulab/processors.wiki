# How to convert from Penn Treebank format to Basic Stanford Dependencies

Two corpora, [GENIA](http://www.geniaproject.org/) and [Wall Street Journal](http://www.cis.upenn.edu/~treebank/home.html), are used for training and each can be found in Penn Treebank format. To convert these files to basic Stanford dependencies (`.conllx` format), you can use the Stanford parser by running the following command from the root directory after unzipping the parser, where `treebank` (the argument for the `-treeFile` option) is the file you want to convert:

    java -cp "*" -mx1g edu.stanford.nlp.trees.EnglishGrammaticalStructure -basic -keepPunct -conllx -treeFile treebank > treebank.conllx

**Note: CoreNLP 3.5.2 and above use Universal Dependencies, so use version 3.5.1.**

The GENIA corpus can be found in Penn Treebank format [here](http://nlp.stanford.edu/~mcclosky/biomedical.html). The `[train|dev|test|future_use].trees` files can be easily converted using the above command. For our copy of the Wall Street Journal, the treebank files are separated into batches in a directory called `wsj` (**note**: use the **combined** format of these files).  Moving/copying this directory into the Stanford parser root directory, the following bash script will convert all batches into a separate directory called `wsj-conllx` (note that this can take over a half hour to finish):

```
base=wsj
outputDir="wsj-conllx"
if [ ! -d ${outputDir} ]; then
	mkdir ${outputDir}
fi
for dir in ${base}/*
do
	resultDir="${outputDir}/`basename ${dir}`"
	if [ ! -d ${resultDir} ]; then
		mkdir ${resultDir}
	fi
	for f in ${dir}/*.mrg
	do
		outputFile="${resultDir}/`basename "${f}" .mrg`.conllx"
		java -cp "*" -mx1g edu.stanford.nlp.trees.EnglishGrammaticalStructure -basic -keepPunct -conllx -treeFile "${f}" > "${outputFile}"
		echo "Processed ${f}, output in ${outputFile}"
	done
done
```

For more information, consult [Stanford Dependencies](http://nlp.stanford.edu/software/stanford-dependencies.shtml), namely the section under "SD for English".