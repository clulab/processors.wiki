To extract mentions from an nxml file:

1. Extract text from nxml file
  ```
  $ ./src/main/scripts/nxml_to_sections.sh <path_to_nxml_file> <output_directory>
  ```

2. Extract mentions from text file
  ```
  $ sbt 'run-main edu.arizona.sista.odin.domains.bigmechanism.dryrun2015.DARPAoutput /output/directory/filename.merged.txt /output/directory/mentions.csv'
  ```