[Docs](https://docs.github.com/en/developers/apps/scopes-for-oauth-apps#available-scopes)

at present, plan is:

| scope | feature |
| --- | --- |
| **repo** | *read* public/private pull request data, including commits for checks, and reviews |
| **read:user** ? | *read* public profile for name and image |
|  **read:org** | *read* public/private orgs for teams (for generating quick team and filter lists) |

---

Check headers to see what OAuth scopes you have, and what the API action accepts:

```sh
$ curl -H "Authorization: token OAUTH-TOKEN" https://api.github.com/users/codertocat -I
HTTP/1.1 200 OK
X-OAuth-Scopes: repo, user
X-Accepted-OAuth-Scopes: user
```

`X-OAuth-Scopes` lists the scopes your token has authorized.

`X-Accepted-OAuth-Scopes` lists the scopes that the action checks for.

---
## SSO for orgs

```json
{
  "errors": [
    {
      "type": "FORBIDDEN",
      "path": [
        "organization",
        "membersWithRole"
      ],
      "extensions": {
        "saml_failure": true
      },
      "locations": [
        {
          "line": 4,
          "column": 5
        }
      ],
      "message": "Resource protected by organization SAML enforcement. You must grant your Personal Access token access to this organization."
    }
  ]
}

```