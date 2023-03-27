This is a placeholder

Class diagram:


![class](https://user-images.githubusercontent.com/8679738/228069395-aa69349b-08cb-4b5e-9d8f-97885f9fd0d6.png)






Sequence diagram:

![sequence](https://user-images.githubusercontent.com/8679738/228069415-77d2604e-5788-4a39-990b-58df5ae69012.png)

1. Something, called Client here, arranges to acquire a reference to a Mention, in this example an EventMention.  This could be a straightforward as generating an instance with the new operator.
1. The client acquires the reference.  In the general case, the client will not know exactly what kind of Mention it has.  It could be any subclass of Mention.
1. To convert the Mention to JSON, the client needs to get the appropriate kind of MentionOps to wrap the Mention and use its knowledge of the Mention type to extract the necessary fields.  The Mention itself unfortunately does not know what kind of MentionOps it needs.  As explained above, MentionOps are used for serialization of which the Mention is blissfully unaware.  The Client, should know what kinds of Mentions it is dealing with and where to find the correct wrapper.  Here the client knows it is using org.clulab.odin.Mentions and that org.clulab.odin.serialization.json.MentionOps knows how to map them.  A different client, like [reach](https://github.com/clulab/reach), which has different kinds of Mentions, would need to ask something else.
1. The MentionOps companion object uses runtime type information and decides to pick an EventMentionOps to provide JSON serialization for an EventMention and creates one.
1. Object MentionOps receives the returned EventMentionOps.
1. It returns the value to the client.
1. A request for JSON conversion is sent to the MentionOps.  Again, the client will generally only know that some subclass of MentionOps has been returned.
1. As part of producing the JSON output, the MentionOps calls jsonAST on itself.
1. The MentionOps uses knowledge it has of the mention type it manages to request specific information from the Mention, here its text.
1. The Mention provides the information.  Mentions have many instance variables, so this small loop is usually repeated multiple times.
1. Some instance variables of Mentions refer to more mentions.  In this example, the EventMention has a trigger, which is a TextBoundMention.  In general, there could be any sublass of Mention here.  In order to 
1. 