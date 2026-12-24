# ArcVeda mock source APIs (synthetic data)

Static paged JSON that behaves like real REST APIs, for practising Fabric's REST connector.

| API | First page | Pages | Next-page field |
|---|---|---|---|
| ATS requisitions | https://dataanalyticsandbi-dotcom.github.io/arcveda-mock-api/v2/requisitions/page_1.json | 3 (25 rows) | `$.next` |
| ATS candidates | https://dataanalyticsandbi-dotcom.github.io/arcveda-mock-api/v2/candidates/page_1.json | 4 (70 rows) | `$.next` |
| CRM opportunities | https://dataanalyticsandbi-dotcom.github.io/arcveda-mock-api/crm/opportunities/page_1.json | 3 (120 rows) | `$.nextRecordsUrl` |

The last page has a null next link. AccountId in CRM matches PSA client_id.
