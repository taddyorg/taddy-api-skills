# Taddy API Metadata Changes

When we notice that a creator has provided incorrect metadata about their podcast, we correct it in our API. Whenever we do so, we provide a reason why and provide transparency on the original value and what we change it to. 

Here are the reasons why we would change the metadata of a podcast:

```graphql
enum TaddyMetadataChangeReason {
  " The content is sexually explicit but hasn't flagged itself as explicit, so Taddy flags it as explicit "
  SEXUALLY_EXPLICIT_CONTENT

  " The feed lists the wrong language, so Taddy sets the right one "
  WRONG_LANGUAGE
}
```

## Get a list of all the edits we've made

`getTaddyMetadataChanges` lists every change Taddy currently has in effect. Use it to see what Taddy changed and why.

```graphql
{
  getTaddyMetadataChanges(page: 1, limitPerPage: 25) {
    uuid
    taddyType
    parentUuid
    field
    action
    value
    originalValue
    reason
    dateChanged
  }
}

" A change Taddy made to what a creator's feed says (e.g. marking a podcast as explicit). "
type TaddyMetadataChange {
  " The uuid of the item that changed "
  uuid: ID!

  " The type of the item: podcastseries or podcastepisode "
  taddyType: String!

  " For an episode: the uuid of its podcast series. Null for a podcast series "
  parentUuid: ID

  " The field Taddy changed: isExplicitContent or language "
  field: String!

  " Taddy's value, as a string: \\"true\\" or \\"false\\", or a value such as \\"ENGLISH\\" "
  value: String!

  " The creator's value, as a string. Null when the feed has no value for this field "
  originalValue: String

  " Why Taddy made the change "
  reason: TaddyMetadataChangeReason!

  " When the change was made (Epoch time in seconds) "
  dateChanged: Int!
}
```

| Argument | Required | Notes |
| --- | --- | --- |
| `page` | no | 1–10000 (default 1). |
| `limitPerPage` | no | 1–50 (default 25). |
| `filterForChangedAfter` | no | Only changes made after this time (Epoch time in seconds). Use it to fetch only what is new since your last sync. |
| `filterForUuid` | no | Only changes for this item. For a podcast series, its episodes' changes are included too. |