# Support Tickets

You can always email `danny@taddy.org`when you need support, but if you rather do so agentically, we also have the option to programmatically create a support ticket.

```graphql
" A support ticket you created for Taddy, e.g. a broken or missing feed or unexpected behaviour "
type SupportTicket {
  " Taddy's unique identifier "
  uuid: ID!

  " Date created (Epoch time in seconds) "
  createdAt: Int

  " The podcastseries the ticket is about (if any) "
  seriesUuid: ID

  " What you reported "
  comment: String

  " (Optional) The url Taddy POSTs to when the ticket is resolved. If provided, we will POST a reponse to this url instead of emailing "
  callbackUrl: String

  " If the ticket is open or resolved "
  status: SupportTicketStatus

  " Date resolved (Epoch time in seconds) "
  resolvedAt: Int

  " Taddy's note on what was done to resolve the ticket "
  resolutionNote: String
}

" The status of a support ticket "
enum SupportTicketStatus {
  " Taddy has not resolved the ticket yet "
  OPEN

  " Taddy has resolved the ticket "
  RESOLVED
}

" Support tickets for a user "
type UserSupportTickets {
  " The user id the support tickets belong to "
  userId: ID

  " The user's support tickets, newest first "
  supportTickets: [SupportTicket]
}
```

## Creating a ticket

```graphql
mutation {
  createSupportTicket(
    comment: "This podcast hasn't updated in months"
    seriesUuid: "cb8d858a-3ef4-4645-8942-67e55c0927f2"
    callbackUrl: "https://example.com/webhooks/taddy-support"
  ) {
    uuid
    status
    createdAt
  }
}
```

| Argument | Required | Notes |
| --- | --- | --- |
| `comment` | yes | What is wrong, max 1000 characters. Say what you expected and what happened. For a missing podcast, include its RSS url. |
| `seriesUuid` | no | The podcast the ticket is about. Leave it out for a podcast that is not on Taddy yet. |
| `callbackUrl` | no | A public `https` url Taddy POSTs to when the ticket is resolved. |

## When your ticket is resolved

If you passed a `callbackUrl`, Taddy sends a POST to that endpoint when the issue is resolved. If you did not pass in a `callbackUrl`, we will email you a response.

```json
{
  "uuid": "1916fc5e-59f0-4c1d-bbba-d5ecce697360",
  "status": "RESOLVED",
  "seriesUuid": "cb8d858a-3ef4-4645-8942-67e55c0927f2",
  "resolutionNote": "Re-crawled the feed",
  "resolvedAt": 1794522454
}
```

## Get a list your open or resolved tickets

```graphql
{
  getMySupportTickets(status: OPEN, page: 1, limitPerPage: 10) {
    userId
    supportTickets {
      uuid
      status
      comment
      seriesUuid
      createdAt
      resolvedAt
      resolutionNote
    }
  }
}
```

`status` is optional (`OPEN` or `RESOLVED`). Default is both.

`page` is 1–1000 (default 1), 

`limitPerPage` is 1–25 (default 10).