To deploy Framna Docs or contribute to the codebase, you must set the required environment variables.

You can find these variables in the [.env.example](https://github.com/shapehq/framna-docs/blob/develop/.env.example) file and the table below.

To set the environment variables locally, copy the [.env.example](https://github.com/shapehq/framna-docs/blob/develop/.env.example) file to .env.local and update the values accordingly.

| Environment Variable                          | Value                                  | Description                                                             |
|------------------------------------------------|------------------------------------------------|-------------------------------------------------------------------------|
| FRAMNA_DOCS_BASE_URL                           | http://localhost:3000                          | Base URL for the deployment.                                |
| FRAMNA_DOCS_PROJECT_CONFIGURATION_FILENAME     | .framna-docs.yml                                | Filename for the project configuration file residing in the repository. See the [Adding Documentation to Framna Docs](https://github.com/shapehq/framna-docs/wiki/Adding-Documentation-to-Framna-Docs) for more information.                      |
| NEXT_PUBLIC_FRAMNA_DOCS_TITLE                  | Framna Docs                                     | Title of the site.                                                   |
| NEXT_PUBLIC_FRAMNA_DOCS_DESCRIPTION            | Documentation for Framna's APIs                 | Metadata description of the site.                                             |
| NEXT_PUBLIC_FRAMNA_DOCS_HELP_URL               | https://github.com/shapehq/framna-docs/wiki     | Link to website where users can learn more about Framna Docs.                                             |
| NEXTAUTH_URL_INTERNAL                         | http://localhost:3000                          | Internal URL for NextAuth.                                              |
| NEXTAUTH_SECRET                               | Use `openssl rand -base64 32` to generate a 32 bytes value. | Secret for NextAuth.                                         |
| REDIS_URL                                     | localhost                                      | URL for Redis.                                                          |
| POSTGRESQL_HOST                               | localhost                                      | Host for PostgreSQL.                                                    |
| POSTGRESQL_USER                               | dbuser                                         | Username for the PostgreSQL database.                                                |
| POSTGRESQL_PASSWORD                           |                                          | Password for the PostgreSQL database.                                                |
| POSTGRESQL_DB                                 | framna-docs                                             | Database name for PostgreSQL.                                           |
| REPOSITORY_NAME_SUFFIX                        | -openapi                                       | Suffix for repository names. Framna Docs only considers repositories with this suffix.                                            |
| HIDDEN_REPOSITORIES                           | acme/foo-openapi                               | Full name of repositories to hide from the project list. |
| GITHUB_WEBHOOK_SECRET                         | Secret specified when [creating the GitHub App](https://github.com/shapehq/framna-docs/wiki/Creating-a-GitHub-App). | Secret for GitHub webhooks.                                  |
| GITHUB_WEBHOK_REPOSITORY_ALLOWLIST            |                                                | Comma-separated allowlist for GitHub webhook repositories. See the [Limiting Pull Request Comments](https://github.com/shapehq/framna-docs/wiki/Limiting-Pull-Request-Comments) article for more information.                              |
| GITHUB_WEBHOK_REPOSITORY_DISALLOWLIST         |                                                | Comma-separated disallowlist for GitHub webhook repositories. See the [Limiting Pull Request Comments](https://github.com/shapehq/framna-docs/wiki/Limiting-Pull-Request-Comments) article for more information.                           |
| GITHUB_CLIENT_ID                              | Client ID of the GitHub App created according to [this article](https://github.com/shapehq/framna-docs/wiki/Creating-a-GitHub-App).                           | Client ID for GitHub App.                                               |
| GITHUB_CLIENT_SECRET                          | Client secret of the GitHub App created according to [this article](https://github.com/shapehq/framna-docs/wiki/Creating-a-GitHub-App).                       | Client secret for GitHub App.                                           |
| GITHUB_APP_ID                                 | ID of the GitHub App created according to [this article](https://github.com/shapehq/framna-docs/wiki/Creating-a-GitHub-App).                                        | App ID for GitHub App.                                                  |
| GITHUB_PRIVATE_KEY_BASE_64                    | Base 64 encoded version of the private key obtained when creating the GitHub App according to [this article](https://github.com/shapehq/framna-docs/wiki/Creating-a-GitHub-App). | Base64 encoded private key for GitHub App.             |

The GitHub private key residing in `GITHUB_PRIVATE_KEY_BASE_64` must be PKCS8. When creating a private key through the GitHub App settings, you'll obtain a PKCS1 key. The key must manually be converted from PKCS1 to PKCS8 before base64 encoding it. This can be done as follows:

```bash
openssl pkcs8 -topk8 -inform PEM -outform PEM -nocrypt \
  -in private-key-pkcs1.pem \
  -out private-key-pkcs8.pem
```

The key can then be base 64 encoded as follows:

```bash
base64 -i private-key-pkcs8.pem | pbcopy
```

The output can be assigned to the `GITHUB_PRIVATE_KEY_BASE_64` environment variable.