**The main idea of this project is to integrate the concept of decentralized identifiers (DID) into the current fediverse.**

Christopher Lemmer-Webber (co-auther of ActivityPub) stated in his RWoT5 paper:

> ActivityPub implementations at the present moment rely on HTTPS as their transport, which in turn relies on two centralized systems: DNS and SSL certificate authorities. Is there any way to bring self-sovereignty to the federated social web?

> https://github.com/WebOfTrustInfo/rwot5-boston/blob/master/topics-and-advance-readings/activitypub-decentralized-distributed.md

He demonstrated the radical concept of DID based actor IDs within ActivityPub - completely freeing actors of all centralized authority.

(Missing point here: )

**We would like to propose a small step in this direction:**

Enabling actors to store and exchange DIDs while still using DNS-based actor-IDs as the primary way to reference service endpoints.

What does that offer?

- verification of accounts, similar to keybase or blogs but  free of a centralized authority
    - See also: https://github.com/tootsuite/mastodon/pull/10414
- migrating an account: already partly solved without DIDs, but DIDs could be an additional trigger for a 'move' activity that even works when the old server is not available anymore
- persistence & discoverability
  - DIDs are built to be valid for a long time - could live longer than DNS service endpoints or the first mastodon accounts/servers (the DID document can be updated in case the account changes)
  - DIDs can be used to exchange contact information, and then point to various services/accounts like a mastodon account: https://uniresolver.io/#did:sov:builder:9xsh5imsp9UMVbsX4sn2Cz

--------------
# on separate page:

### Note to self: 

Question we would like to have answers to:
- What's the plan for triggering the refollow from followers on another instance?
- What's the timeplan for implementing the complete move functionality? (We want to do something that's very similar to the UI that's needed to enter the old instance as "also_known_as")
- Is it wise to also make use of the "also_known_as" list? Any compatibility problems because of that?


