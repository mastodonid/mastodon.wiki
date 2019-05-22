Christopher Lemmer-Webber (co-auther of ActivityPub) stated in his RWoT5 paper:

> ActivityPub implementations at the present moment rely on HTTPS as their transport, which in turn relies on two centralized systems: DNS and SSL certificate authorities. Is there any way to bring self-sovereignty to the federated social web?

> https://github.com/WebOfTrustInfo/rwot5-boston/blob/master/topics-and-advance-readings/activitypub-decentralized-distributed.md

He demonstrated the radical concept of DID based actor IDs - completely freeing actors of all centralized authority.

**The main idea of this project is to integrate the concept of decentralized identifiers (DID) into the current fediverse.**

What are DIDs?

> DIDs are fully under the control of the DID subject, independent from any centralized registry, identity provider, or certificate authority. DIDs resolve to DID Documents — simple documents that contain proof purposes, verification methods, and service endpoints.
> 
> Source: https://w3c-ccg.github.io/did-spec/


Our approach is to make using DIDs in ActivityPub an optional feature that is fully compatible with the existing network.

**Actors should be able to store and exchange DIDs while keeping DNS-based actor-IDs the primary way to reference service endpoints.**

What does that offer?

- **verification of accounts**, [similar to keybase or blogs](https://github.com/tootsuite/mastodon/pull/10414) but free of a centralized authority.
- **persistence & discoverability**
  - DIDs are built to persist - they could live longer than DNS service endpoints or the first mastodon accounts/servers, by pointing the DID document to a new account
  - DIDs can be used to exchange contact information and point to various services/accounts like a mastodon account: https://uniresolver.io/#did:sov:builder:9xsh5imsp9UMVbsX4sn2Cz
- **migration of accounts**: already partly solved without DIDs, but DIDs could be an additional trigger for a 'move' activity that even works when the old server is not available anymore https://github.com/tootsuite/mastodon/issues/177#issuecomment-455547349


---

What do you think about it, do you have any objections?
We would like to align our efforts with the current work on the 'migrate account' functionality.

Our first step would be to store DIDs in actor profiles. Is there any problem to store them in the "also_known_as" list? Are there any incompatibilities with the planned migrate functionality?




Adding DIDs to actor profiles could simply look like this:

```
{"@context": "https://www.w3.org/ns/activitystreams",
     "type": "Person",
     "id": "https://social.example/alyssa/",
     "name": "Alyssa P. Hacker",
     "preferredUsername": "alyssa",
     "summary": "Lisp enthusiast hailing from MIT",  
-->  "also_known_as": ["did:sov:123hsf456dfg", "alyssa@old-server"],
     "inbox": "https://social.example/alyssa/inbox/",
     "outbox": "https://social.example/alyssa/outbox/",
     "followers": "https://social.example/alyssa/followers/",
     "following": "https://social.example/alyssa/following/",
     "liked": "https://social.example/alyssa/liked/"}
```

The solution to Zooko's triangle is to create links between multiple representations. Such that an identity representation is given by the composition of several independent ID schemes.

**"The Ecosystem Is Moving" when "The People Are Moving"**


