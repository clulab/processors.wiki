Welcome to the `processors` wiki!

#Getting Started
- create a dataset
- train a classifier with the dataset
- use the classifier to classify new data

A dataset is composed of datums. For example, let's say we want to classify spam and we have the following two documents:

doc1: "hello mithun"
doc2: "buy viagra"

The first one is not span, the second one probably is. First, you need to create a Datum for each document.
We will use the BVFDatum [1] which we use for boolean features. You can create your datums like this:

val datum1 = new BVFDatum[String, String]("NotSpam", Array("hello", "mithun"))
val datum2 = new BVFDatum[String, String]("Spam", Array("buy", "viagra"))

Note that the first argument to BVFDatum is the label and the second is the sequence of features.

Next, you want to build a dataset. We need a BVFDataset [2] since we are using BVFDatum. We also want to populate it with our datums.

val dataset = new BVFDataset[String, String]
dataset += datum1
dataset +1 datum2

Now that we have a dataset, lets make a clasifier and train it. We will use a PerceptronClassifier [3].

val perceptron = new PerceptronClassifier[String, String]
perceptron.train(dataset)

This classifier can now be used to predict labels for new datums.

val datum3 = new BVFDatum[String, String]("Spam", Array("buy", "something", "else"))
val label = perceptron.classOf(datum3)

And hopefully the perceptron will predict that this new document is spam.

This is an artificial example that I just made up, but I think this should be enough for you to start playing with the classifiers in processors.
There are more classifiers and other types of datums. Also, classifiers have hyperparameters in their constructors.
I used the default ones, but it may be a good idea to use different ones.
Try to take a look at the code, or even better, try to classify some data.
See you tomorrow.

[1] https://github.com/clulab/processors/blob/8df48f1f8f21bc53cd07e3d321405590d980ae7f/main/src/main/scala/org/clulab/learning/Datum.scala#L42
[2] https://github.com/clulab/processors/blob/8df48f1f8f21bc53cd07e3d321405590d980ae7f/main/src/main/scala/org/clulab/learning/Dataset.scala#L59
[3] https://github.com/clulab/processors/blob/8df48f1f8f21bc53cd07e3d321405590d980ae7f/main/src/main/scala/org/clulab/learning/PerceptronClassifier.scala#L21

#For RVF Data
Then what you need to do is make a Counter [1] object and fill it with your features:

val counter = new Counter[String]
counter.setCount("feature1", 5.3)
counter.setCount("feature2", 8.5)
...

then you build your RVFDatum [2] with your counter:

val datum = new RVFDatum[String, String]("LABEL", counter)

then you build your RVFDataset [3]:

val dataset = new RVFDataset[String, String]
dataset += datum
// add all your datums to the dataset

next, you probably want to scale your features to be between -1 and 1 [4]:

val scaleRanges = Datasets.svmScaleDataset(dataset, lower = -1, upper = 1)

Note that the dataset was scaled in place, scaleRanges contains the scales of each feature, but you can probably ignore it.

Then, use the dataset to train a classifier as in the previous email.

And last, use your classifier to classify some new stuff.


[1] https://github.com/clulab/processors/blob/8df48f1f8f21bc53cd07e3d321405590d980ae7f/main/src/main/scala/org/clulab/struct/Counter.scala#L16
[2] https://github.com/clulab/processors/blob/8df48f1f8f21bc53cd07e3d321405590d980ae7f/main/src/main/scala/org/clulab/learning/Datum.scala#L71
[3] https://github.com/clulab/processors/blob/8df48f1f8f21bc53cd07e3d321405590d980ae7f/main/src/main/scala/org/clulab/learning/Dataset.scala#L221
[4] https://github.com/clulab/processors/blob/8df48f1f8f21bc53cd07e3d321405590d980ae7f/main/src/main/scala/org/clulab/learning/Datasets.scala#L60

