[Explorer](https://docs.github.com/en/graphql/overview/explorer)

```graphql
query User { 
  viewer { 
    login
    name
    avatarUrl
    id
  }
}
```

```graphql
query OrganizationUsers($login: String!, $after: String) {
  organization(login: $login) {
    membersWithRole(first: 10, after: $after) {
      pageInfo {
        hasNextPage
        endCursor
      }
      nodes {
        name
        avatarUrl
        id
        login
      }
    }
  }
}
```

```graphql
{
  ...rateLimit
}

fragment rateLimit on Query {
  rateLimit {
    limit
    cost
    nodeCount
    remaining
    resetAt
  }
}
```

```graphql
query PullRequestsWithReviews($name: String!, $owner: String!, $prCount: Int = 5, $reviewsCount: Int = 5, $after: String) {
  repository(name: $name, owner: $owner) {
    name
    ...pullRequests
  }
}

fragment pullRequests on Repository {
  pullRequests(first: $prCount, states: [OPEN], after: $after) {
    pageInfo {
      hasNextPage
      endCursor
    }
    nodes {
      number
      baseRefName
      headRefName
      labels(first: 10) {
        nodes {
          name
        }
      }
      repository {
        id
      }
      updatedAt
      id
      createdAt
      url
      title
      isDraft
      mergeable
      ...commits
      author {
        login
        avatarUrl
      }
      reviewRequests(first: 1) {
        nodes {
          requestedReviewer {
            ... on User {
              userName: name
              userAvatarUrl: avatarUrl
            }
            ... on Team {
              teamName: name
              teamAvatarUrl: avatarUrl
            }
          }
        }
      }
      reviews(first: $reviewsCount, states: [CHANGES_REQUESTED, APPROVED]) {
        nodes {
          url
          createdAt
          state
          authorAssociation
          author {
            login
            avatarUrl
          }
          onBehalfOf(first: 1) {
            nodes {
              login: name
              avatarUrl
            }
          }
        }
      }
    }
  }
}

fragment commits on PullRequest {
  commits(last: 1) {
    nodes {
      commit {
        commitUrl
        message
        status {
          contexts {
            description
            avatarUrl
            state
          }
          state
        }
      }
    }
  }
}
```