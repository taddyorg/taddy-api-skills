# Taddy API Blocked Feeds

When we notice that a podcast violates our [Taddy API Distribution Policy](https://taddy.org/terms-of-service/distribution-policy), we block the content from our directory. Whenever we do so, we provide a reason why/. 

Here are the reasons why we block a podcast from our directory:

```graphql
enum TaddyBlockedFeedReason {
  " The feed is spam rather than genuine content (e.g. keyword stuffing, primarily advertising with little other substance, or mass-produced low-quality episodes) "
  SPAM

  " Another feed on Taddy API has the same content "
  DUPLICATE_FEED

  " The feed is a private podcast feed and not meant to be public "
  PRIVATE_PODCAST_FEED

  " The feed republishes someone else's content, or uses their name or brand, without permission "
  VIOLATES_COPYRIGHT_OR_TRADEMARK

  " The creator asked Taddy API to remove their feed from our directory "
  CREATOR_ASKED_TO_REMOVE_FROM_DIRECTORY
}
```

## Get a list of all the blocked feeds on Taddy API

`getTaddyBlockedFeeds` lists every blocked feed on Taddy API. Use it to see what Taddy blocked and why.

```graphql
{
  getTaddyBlockedFeeds(page: 1, limitPerPage: 25) {
    uuid
    taddyType
    reason
    dateChanged
  }
}

type TaddyBlockedFeed {
  " The uuid of the blocked item "
  uuid: ID!

  " The type of the item: podcastseries, comicseries, creator or hostingprovider "
  taddyType: String!

  " Why Taddy blocked the item "
  reason: TaddyBlockedFeedReason!

  " When the item was blocked (Epoch time in seconds) "
  dateBlocked: Int!
}
```

| Argument | Required | Notes |
| --- | --- | --- |
| `page` | no | 1–10000 (default 1). |
| `limitPerPage` | no | 1–50 (default 25). |
| `filterForChangedAfter` | no | Only blocked feeds made after this time (Epoch time in seconds). Use it to fetch only what is new since your last sync. |
| `filterForUuid` | no | Check if this item is blocked |