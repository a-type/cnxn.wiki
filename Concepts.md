This is going to start out as a loosely structured brain-dump of the roadmap for cnxn.

# Goals

1. Fix social media
2. Fix data ownership
3. Fix internet content monetization

Which presumes these things are broken, as such:

## Social media is broken

1. Social media has quietly evolved into an influence marketplace where unknown people (or not-people) compete and buy loudspeakers to broadcast messages to the masses. This comes both in the form of advertisement and celebrity ("influencers"), who are increasingly only human avatars for advertisements.
2. Social connections are no longer mutual. "Following" is really just online stalking. People even acknowledge that (in jest). In order to share with our trusted friends we must also allow strangers access, most importantly including the owners of our platforms and those they partner with. Although Facebook requires mutual consent to form Friendships, it is also a hub of unidirectional relationships in the form of Pages. Others are worse off; Twitter and Instagram both model on 'following' with no expectation of mutual connection.
3. Conversation defaults to public forum. This is a complete disconnect from normal human social interaction. Conversations should by default be private and personal. Everyone knows comment sections are awful. Why do we keep making them? These concepts have created unhealthy and unnatural feedback loops and are now beholden to their own expectations. A clean break is needed to restore normal social communication - if you want to comment on what someone has said or done, you do so to them directly. You cannot publicly shame someone if your communication is direct. You can't engage in online trolling or feed trolls if you only talk to someone you know and trust (unless you're friends with a troll, in which case that's your choice).

## Data ownership is broken

This hardly needs saying at this point, but all the content you put on the internet goes in someone else's server, and usually they have the right to keep it, copy it, sell it, etc. GDPR is a good step toward sanity, but it's an attempt to solve the problem by regulation instead of design. Our social platforms should be designed to make us the owners of our own identities. There shouldn't be a requirement to give our content to a corporation in order to make it accessible to others.

## Content monetization is broken

All current ways people attempt to monetize their content are anti-user.

1. Advertising is anti-user. No one likes ads. Choosing to use ads in order to profit from your online presence is essentially choosing to degrade your readers' experiences to make money. And users are getting wise and using blockers, which just puts them in conflict with the people they fundamentally want to appreciate for the content they provide. It's an awkward and subtly hostile relationship.
2. Paid removal of advertising is just using advertising's hostility to broker a hostage situation where your user pays the ransom.
3. Paid subscriptions are sane and fair, but people are not yet accustomed to them and there's an overwhelming number of things to subscribe to. A lot of services try to ease this shock by offering some level of access for free before putting up the paywall. But this only makes the subscription feel less substantial because the content feels gated artificially. Consumers don't understand the cost of providing content in the classical internet model. Attempts to soften the blow only increase consumers' ignorance by making the content feel too freely available. That being said, this is probably the best classical model for financing content production, it's just that everyone still expects the internet to be free.

# Concepts

cnxn embraces the following concepts in an attempt to accomplish the goals:

## No Public Content

There is no publicly available content. All content requires relationship to access. This means there's no platform for advertisement, celebrity or influence-peddling. The choice to receive content is consciously made by every individual user.

For mutual relationships, content sharing is free. Friends can keep up with each other freely once they are connected.

For non-mutual relationships, content is paid. Users can purposefully commit to pay a subscription in order to gain one-way access to a subset of a user's content output, and only if the producer consents to sell some portion of their content this way.

## Fully P2P

The network of content is completely P2P with no centralized database. Collect any connected subset of users on the network and take the union of their shared data, and it will be different. Users host their own content on their own device(s). It's replicated to those who they have formed connections with.

P2P helps to both enforce data ownership by design, and to lower the centralized costs of creating the platform.

A user's content is self-replicated among their own devices. Redundancy is simply installing the app on multiple devices.

### Failure Recovery

In the event a user loses all data on all devices, their data could be at least partially recovered by syncing it backward from the replications stored on devices of connected peers. A paid super-peer could be available to host backups in a dedicated fashion.

## Online Presence

Because user data must first leave a user's device via a peer connection before it can reach the network at large, some level of mutual presence must be achieved before content is seen by others. Redundant devices or conventional commodity servers could be utilized to increase the chance of mutual presence. The chance also increases as a user's network grows and users utilize the app more frequently.

Users could also choose a "present only" mode, where content can only be accessed when that user is online. This could perhaps be available for specific subsets of content (channels). Or, as a starting point, this could be a good novelty for an MVP.

## Relationships and Content Transferral

Each user keeps a local database of their own content. This database is synced between their devices.

When you enter a relationship with someone (mutually), you begin replicating their content and they do yours. Replicated content from other users is read-only.

## Paid Unidirectional Relationships

Users can monetize their content presence by engaging in a content brokerage via third-party brokers. The user agrees with the broker to sell a certain subset (channel) of content and negotiates a subscription price. The broker is then responsible for accepting requests from users to subscribe to that content, enforcing the subscription payment, and replicating the content to subscribing users.

When a user starts selling content via broker, their paid content channels are immediately synced to the always-online broker nodes. This gives that content a priority network presence compared to standard p2p content. The brokers persist the data and are good-faith actors, removing content when the user decides to delete it.

Public brokers must be trusted to correctly broker subscriptions, pay creators, and remove deleted content. However, users or organizations could self-host a persistent broker. Public brokers provided by "us" might levy a tax on payments in order to fund service. Private brokers could provide 100% profit to the organization, although the organization would also be responsible for hosting and availablility.

An "in house" broker might also be an option, where an individual user peer could self-broker subscriptions for their own content and peer directly to subscribers. However, such a deal is subject to all the limitations of standard p2p data.

Differentiating these options will be important for consumer education and branding purposes. Users shouldn't blame the platform itself if a private or self-hosted broker is not available to serve subscribed content. An understandable and visible abstraction is required to explain to subscribers what they are actually doing.

