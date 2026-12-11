Contains the OpenAPI specs used in Budibase [REST Templates](https://docs.budibase.com/docs/rest-templates)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## Self-hosted workplace integrations

Budibase lists published templates under **Workspace Settings → APIs → API Specs → Pre-built OpenAPI templates**. Select **Connect** to use one. To test a local spec during development, use **Import OpenAPI spec** on the same screen.

Set the base URL to your instance, including any installation subpath. Store credentials in the connection's **Authentication** settings and select that authentication for each query.

| Template | Authentication | First query | API reference |
| --- | --- | --- | --- |
| [OpenProject](openproject/openapi.yaml) | Basic auth with `apikey` as the username and a personal API token as the password | `listProjects` | [OpenProject API v3](https://community.openproject.org/api/v3/spec.json) |
| [Nextcloud](nextcloud/openapi.yaml) | Basic auth with the account name and an app password | `listShares` | [Nextcloud OCS Share API](https://github.com/nextcloud/server/blob/master/apps/files_sharing/openapi.json) |
| [Matrix](matrix/openapi.yaml) | Bearer auth with an access token from the destination homeserver | `getTokenOwner` | [Matrix Client-Server API](https://spec.matrix.org/latest/client-server-api/api.json) |
| [XWiki](xwiki/openapi.yaml) | Basic auth with an XWiki account for private pages | `searchPages` | [XWiki REST API documentation](https://www.xwiki.org/xwiki/bin/view/Documentation/UserGuide/Features/XWikiRESTfulAPI) |

The XWiki template is based on the official REST documentation. Set the base URL to include `/xwiki` if your deployment uses that context. For nested pages, take `spacePath` and `pageName` from the REST link in the search result. For example, a link ending in `/spaces/Policies/spaces/Procurement/pages/WebHome` uses `Policies/spaces/Procurement` and `WebHome`.

### Try an approval workflow

1. Create a request in Budibase with a subject and the Nextcloud path of an existing evidence file. Use `searchPages` and `getPage` to look up the XWiki policy, then record its `xwikiAbsoluteUrl` on the request before approving it.
2. Use `listProjectTypes` to find the type's `_links.self.href`. Pass it as `_links.type.href` to `createWorkPackage`, along with the request subject and policy link. Save the returned work package `id` on the request.
3. Use `createShare` to grant a designated Nextcloud account read-only access. Set `shareType` to `0` and `permissions` to `1`. Save the share ID from `ocs.data.id` so the workflow can revoke it later.
4. Use `listJoinedRooms` to get the ID of a room without end-to-end encryption. Use `sendRoomMessage` to announce that a request is ready for review. Use a transaction ID derived from the request ID and reuse it for retries of the same notification.

Nextcloud share results include a status at `ocs.meta`. When updating an OpenProject work package, fetch its current `lockVersion` first and pass it to the update query. Save successful work package and share IDs before continuing so a retry can resume from the first incomplete step.

