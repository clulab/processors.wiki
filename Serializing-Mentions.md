This is a placeholder

Class diagram:


![class](https://user-images.githubusercontent.com/8679738/228069395-aa69349b-08cb-4b5e-9d8f-97885f9fd0d6.png)






Sequence diagram:

![sequence](https://user-images.githubusercontent.com/8679738/228069415-77d2604e-5788-4a39-990b-58df5ae69012.png)

1. Something, called Client here, arranges to acquire a reference to a Mention, in this example an EventMention.  This could be a straightforward as generating an instance with the new operator.
1. The client acquires the reference.  In the general case, the client will not know exactly what kind of Mention it has.  It could be any subclass of Mention.
1. To convert the Mention to JSON, the client needs to get the appropriate kind of MentionOps to wrap the Mention and use its knowledge of the Mention type and the serialization format to extract the necessary fields.  The Mention itself unfortunately does not know what kind of MentionOps it needs.  As explained above, MentionOps are used for serialization of which the Mention is blissfully unaware.  The client should know what kinds of Mentions it is dealing with and where to find the correct wrapper.  Here the client knows it is using org.clulab.odin.Mentions and that org.clulab.odin.serialization.json.MentionOps knows how to map them.  A different client, like [reach](https://github.com/clulab/reach), which has different kinds of Mentions, would need to ask something else.
1. The MentionOps companion object uses runtime type information and decides to pick an EventMentionOps to provide JSON serialization for an EventMention and creates one.
1. Object MentionOps receives the returned EventMentionOps.
1. It returns the value to the client.
1. A request for JSON conversion is sent to the MentionOps.  Again, the client will generally only know that some subclass of MentionOps has been returned.
1. As part of producing the JSON output, the MentionOps calls jsonAST on itself.
1. The MentionOps uses knowledge it has of the mention type it wraps to request specific information from the Mention, here its text.
1. The Mention provides the information.  Mentions have many instance variables, so this small loop is usually repeated multiple times.
1. Some instance variables of Mentions refer to more mentions.  In this example, the EventMention has a trigger, which is a TextBoundMention.  In general, there could be any subclass of TextBoundMention here.  In order to convert the trigger to JSON, the EventMentionOps calls an internal method called triggerAST.  Subclasses of EventMentionOps may want to override this this method.
1. Since the exact kind of trigger may not be known, the EventMentionOps calls its own asMentionOps on the trigger.  Subclasses can override this conversion if necessary.
1. In this case, asMentionOps defers to the companion object's apply method for the conversion.  This is the same procedure that the client used for the original EventMention.  A subclass of EventMentionOps that wraps an EventMention with a different kind of trigger would want to perform a different conversion.
1. The appropriate kind of MentionOps is returned.
1. The MentionOps for the trigger has been acquired.
1. The EventMentionOps uses it to get the jValue for the trigger.
1. It gets returned.
1. The jValue for the trigger is known to EventMentionOps.
1. It gets combined with other JSON information to produce the jValue for the entire EventMention.
1. The jValue is converted into a String containing the JSON serialization of the EventMention.  This is performed in a library dependency.
1. The EventMentionOps receives the json.
1. It gets returned to the client.
1. At this point, the MentionOps is no longer needed and as soon as no references are held, by the client, for example, it can be finalized.
1. After the MentionOps, which had wrapped the Mention, has been finalized, the Mention itself can be finalized as well.
1. The client can now work with the JSON serialization in string form.
