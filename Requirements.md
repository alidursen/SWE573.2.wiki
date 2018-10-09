## Requirements
1. The system shall display _Twitter discussions_ in a tree structure.
    1. Every node shall correspond to a Tweet.
    1. Children of a given node shall correspond to replies to that node.
    1. Root Tweet shall be provided by users by Tweet id or URL.
1. By default, reply levels should be displayed one level at a time, ie. no immediate loading of every reply.
    1. Loading of replies shall require user input.
    1. Population of a particular level shall be bounded.
1. The system shall display _Twitter threads_ in an in-depth fashion.
    1. User shall input whether a given id is of a thread.
    1. All thread Tweets shall be displayed at once.
    1. Displaying replies by others shall require user input.

### Glossary
1. Twitter discussion: A set of Tweets that contain one _Initializer_ and replies to other tweets in the set.
1. Initializer: A single tweet. May be a reply to other tweets, but they are not part of the discussion.
1. Twitter thread: A Twitter discussion containing a _chain_ initialized by the Initializer.
1. Chain: A linearly ordered set of tweets, all authored by the same account, such that each one except the last is a reply to next one. Last one shall be called Initializer.