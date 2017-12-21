Welcome to the github-sa wiki!

This is for temporal notes

Example of search query using GraphQL API

```
{
  search(query: "user:magento repo:magento2", type: ISSUE, first: 10) {
    pageInfo {
      hasNextPage
      endCursor
    }
    issueCount
    edges {
      node {
        ... on Issue {
          title
          number
          locked
          state
          url
          comments(first:10) {
            edges {
              node {
                bodyText
              }
            }
          }
        }
      }
    }
  }
}
```