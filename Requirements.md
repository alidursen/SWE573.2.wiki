# Requirements
### 1. User Interactions
1. The system shall ask of the user by a specific Tweet by its id or URL, henceforth called the Initializer.
1. If the system determines given Initializer belonging in a Thread, it shall ask the user for confirmation.
1. The system shall wait for user input to display new Reply Blocks. (See 2.3.1)
1. The system shall wait for user input to display replies to a currently loaded Tweet. (See 2.4)
### 2. Tweet Visualization
1. The system shall, given an Initializer, display _Twitter discussions_ in a tree structure.
    1. Every node shall correspond to a Tweet.
    1. Children of a given node shall correspond to replies to that node.
1. Discussions initialized by a _popular tweet_ shall order replies by _Interaction count_.
    1. System shall allow the user to change Retweet and Like weight in Interaction count.
    1. Other Discussions shall order replies by composition time.
1. The system shall display replies as Reply Block at a time.
    1. Loading next Reply Block shall require user input.
1. Loading replies to a Tweet shall require user input.
1. For a Thread, its _chain_ shall be completely loaded and displayed without further action.
    1. Thread replies that don't belong in chain shall be displayed upon user input.
    1. Non-chain replies shall be displayed starting with Initial author's replies first. Author replies to a Tweet, if multiple, are sorted by composition time.
    1. Non-chain, different-author replies shall be ordered by composition time.
### 3. Data Storage
1. The system shall not ask nor store any info of the user.
1. The system shall permanently store only Initializer data: [id, content, times viewed, Reply-Retweet-Like count as of last viewing]
1. The system shall store a Thread's information for one hour after its last request.

## Glossary
1. Chain: A set of multiple Tweets with one Initializer that satisfy the following conditions:
    * All Tweets are authored by the same user account.
    * Each Tweet is either the Initializer or replies to other tweets in the set.
    * Each Tweet has at most one reply in the set.
    * Any Tweet that does not have a reply in the set must not have a reply by the original author that does not live in the set.
1. Initializer: A single public tweet whose id or URL must be supplied by the user.
1. Interaction count: A linear combination of Reply, Retweet, Like counts.
1. Popular Tweet: A Tweet with more than 10 replies.
1. Reply Block: A set of 10 or less replies to a Tweet to be displayed on screen at a time.
1. Reply Level: Tweets that are same reply-distance away from the Initializer are said to be in the same Reply Level.
1. Twitter: A web service that allows users to send messages of at most 280 characters. Messages can be replied, relayed or liked by other users. These messages are called _Tweets_.
1. Twitter Discussion: A set of public Tweets that contain one _Initializer_ and replies to other tweets in the set.
1. Twitter Thread: A Twitter discussion containing a _chain_ initialized by the Initializer.