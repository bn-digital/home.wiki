## Key/Value store

[Vault by HashiCorp](https://www.vaultproject.io/)

### **Endpoint**

[BN Vault](https://vault.bndigital.dev)

> For authentication, generate Github Token as [discussed](https://github.com/bn-digital/home/discussions/25#discussioncomment-1248114)

### **Path pattern**

`/secrets/projects/:project`

| Project | Description |
| --- | --- |
| Project | Name of current project - used as only one root for all dependent configurations and credentials |

### **Materialized path pattern** 

`:provider/:service/:environment`

| Parameter | Description |
| --- | --- |
| Provider | Represents third party which provides configuration |
| Service | Optionally, application name in case of multiple |
| Environment | Optionally, environment name (could be one of: `development` | `staging` | `production` |

### **Key pattern** 

`kebab-case`

> Consistent naming desired, as well as environment naming convention. Also, credentials are grouped by application, avoiding extra prefixing

### Usage 

#### Examples

`APP_GOOGLE_CLIENT_SECRET` environment variable
`projects/app/google/client-secret` secret path

#### Local provisioning

To populate, perform next steps:

1. Add [@bn-digital/vault](https://www.npmjs.com/package/@bn-digital/vault-env) in `package.json` `devDependencies`
2. Create `.env.dist` if your package require dynamic configuration
3. Populate `.env.dist` with required keys and complete paths to your secret as value [see sample](#examples)
4. Create `.env` with following content (it will not be replaced after pulling values from Vault):

```dotenv
VAULT_ENDPOINT=${{ vault-url }} # something like https://vault.acme.com
GITHUB_TOKEN=${{ github-token }} # something like ghp_50005b28B37VAlq8aaAQm19a
``` 

5. Prepend that command in `start` script for your convenience:
```json
{
  "scripts": {
    "start": "vault-env && webpack serve --mode=development"
  }
}
```