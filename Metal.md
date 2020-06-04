# Metal, the Multi-task Learning Framework for Sequence Modeling

`Metal` is a multi-task learning framework inspired by [Collobert and Weston's famous paper](https://dl.acm.org/doi/pdf/10.1145/1390156.1390177), but adapted for sequence modeling. It comes with its own simple domain-specific language (DSL) that allows you to ramp up sequence models for various NLP tasks (e.g., part-of-speech tagging, named entity recognition, semantic role labeling), without writing any actual code. `Metal` supports the expected deep learning components for sequence modeling, e.g., biLSTMs, CRF layers, character-level encoders, etc. 

`Metal` is implemented on top of [`DyNet`](https://dynet.readthedocs.io/), using our own Scala packaging in the [`fatdynet`](https://github.com/clulab/fatdynet) project. 

## Training a Single Task

Let's start with a simpler task: named entity recognition (NER). The steps in training such a task in `Metal` are:

### 1. Preparing the datasets

`Metal` expects the data for most of its tasks (note: there are exceptions, see [Semantic Role Labeling](https://github.com/clulab/processors/wiki/Metal#semantic-role-labeling)) to be formatted in a simple two-column format, where the first column contains the words, and the second column contains the labels to be learned. An empty line should be included between sentences. For example, our NER dataset looks like this:

```
Peter   B-PER
Blackburn       I-PER

BRUSSELS        B-LOC
1996-08-22      O

The     O
European        B-ORG
Commission      I-ORG
...
```
The labels do not have to be in the Beginning/Inside/Outside (BIO) format shown above. For example, they can be part-of-speech tags (see next section). But, if they are in the BIO format, `Metal` enforces additional constraints at runtime, e.g., an `I-X` tag cannot follow a `B-Y` one. 

### 2. Configuring the task

Edit the task configuration to adjust it to your needs. For example, this is the [configuration file]() for the NER models we currently use:

```
mtl {
  maxEpochs = 50
  epochPatience = 5
  numberOfTasks = 1

  layers {
    initial {
      learnedWordEmbeddingSize = 128
      charEmbeddingSize = 32
      charRnnStateSize = 16
      c2i = "org/clulab/c2i-en.txt"
    }

    intermediate1 {
      rnnStateSize = 128
      useHighwayConnections = true
      numLayers = 1
    }
  }

  task1 {
    name = "En NER"
    train = "dynet/en/ner/train.txt"
    dev = "dynet/en/ner/dev.txt"
    test = "dynet/en/ner/test.txt"
    type = "basic"

    layers {
      final {
        inference = "viterbi"
      }
    }
  }
}
```

Minimally, you have to adjust the `mtl.task1.train`, `mtl.task1.dev`, and `mtl.task1.test` parameters to point to your dataset. The above configuration should produce (at or near) state-of-the-art performance as is. 
This configuration replicates the LSTM-CRF approach in [Lample et al., 2016](https://arxiv.org/pdf/1603.01360.pdf).
So, if you just want to get started quickly, you can move on to the next step, training a `Metal` classifier. 

For the more curious reader, below is a description of the parameters in the configuration file for a single task:

Parameter | Description | Default value
--- | --- | ---
`mtl.maxEpochs` | Maximum number of epochs for training | 100
`mtl.epochPatience` | Early stopping threshold, i.e., stop training if performance on dev does not improve for this many epochs | 5
`mtl.numberOfTasks` | How many tasks are trained jointly in this MTL setup | N/A
`mtl.layers` | Configuration of layers shared between all tasks | N/A
`m.l.initial` | Initial layer in the network, which creates word embeddings. Each word embedding is a concatenation of at least three vectors: (a) a static embedding, i.e., an embedding that is _not_ updated during training, which by default is set to GloVe embeddings (see the paragraph after the table for information on how to change it); (b) a learned word embedding that is adjusted during training; and (c) a character encoding that is produced by a biLSTM over the characters in the word. For more specialized tasks, there are additional components in the word embedding (see the Semantic Role Labeling section). | N/A
`m.l.i.learnedWordEmbeddingSize` | The size of the learned word embedding | 128
TODO | | 

### 3. Training the task

### 4. Testing a trained model

## Temporal Averaging

## Multi-task Learning

## Semantic Role Labeling