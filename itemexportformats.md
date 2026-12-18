# ItemExportFormats Endpoints
[Back to the list of all defined endpoints](endpoints.md)

An item export format describes a supported way to export items of a given entity type with the allowed molteplicities (single, multi, single and multi).

## Main Endpoint
**/api/integration/itemexportformats**

Provide access to all the supported formats. The full JSON response document is as follow

```json
{
  "_embedded": {
    "itemexportformats": [
      {
        "id": "endnote",
        "mimeType": "application/x-endnote-refer; charset=UTF-8",
        "entityType": "Publication",
        "molteplicity": "SINGLE",
        "type": "itemexportformat",
        "_links": {
          "self": {
            "href": "http://localhost:8080/server/api/integration/itemexportformats/endnote"
          }
        }
      },
      {
        "id": "bibtex",
        "mimeType": "application/x-bibtex; charset=UTF-8",
        "entityType": "Publication",
        "molteplicity": "SINGLE",
        "type": "itemexportformat",
        "_links": {
          "self": {
            "href": "http://localhost:8080/server/api/integration/itemexportformats/bibtex"
          }
        }
      },
      {
        "id": "publication-xml",
        "mimeType": "application/xml; charset=UTF-8",
        "entityType": "Publication",
        "molteplicity": "SINGLE_AND_MULTIPLE",
        "type": "itemexportformat",
        "_links": {
          "self": {
            "href": "http://localhost:8080/server/api/integration/itemexportformats/publication-xml"
          }
        }
      },
      {
        "id": "person-pdf",
        "mimeType": "application/pdf",
        "entityType": "Person",
        "molteplicity": "SINGLE",
        "type": "itemexportformat",
        "_links": {
          "self": {
            "href": "http://localhost:8080/server/api/integration/itemexportformats/person-pdf"
          }
        }
      },
      {
        "id": "person-csv",
        "mimeType": "text/csv",
        "entityType": "Person",
        "molteplicity": "MULTIPLE",
        "type": "itemexportformat",
        "_links": {
          "self": {
            "href": "http://localhost:8080/server/api/integration/itemexportformats/person-csv"
          }
        }
      }
    ]
  },
  "_links": {
    "self": {
      "href": "http://localhost:8080/server/api/integration/itemexportformats"
    },
    "search": {
      "href": "http://localhost:8080/server/api/integration/itemexportformats/search"
    }
  },
  "page": {
    "size": 20,
    "totalElements": 5,
    "totalPages": 1,
    "number": 0
  }
}
```

Return codes:
* 200 OK - if the operation succeed

## Single ItemExportFormats
**/api/integration/itemexportformats/<:string>**

Provide detailed information about a specific item export format. An example JSON response document:
```json
{
    "id": "person-pdf",
    "mimeType": "application/pdf",
    "entityType": "Person",
    "molteplicity": "SINGLE",
    "type": "itemexportformat",
    "_links": {
        "self": {
            "href": "http://localhost:8080/server/api/integration/itemexportformats/person-pdf"
        }
    }
}
```

Return codes:
* 200 OK - if the operation succeed
* 404 Not found - if a format with the given id doesn't exist
* 405 Method Not Allowed - for any verb other than GET (the endpoint is read-only)

## Search methods
#### byEntityTypeAndMolteplicity
**/api/integration/itemexportformats/search/byEntityTypeAndMolteplicity?entityTypeId=<:string>&molteplicity=<:string>**

It returns the list of the supported item export formats for the given entity type and molteplicity.

The supported parameters are:
* page, size [see pagination](README.md#Pagination)
* entityTypeId: optional, the entity type to filter on (e.g. `Publication`, `Person`), compared exactly (case-sensitive). When omitted or empty no entity type filter is applied. Formats without an entity type are always included.
* molteplicity: see `org.dspace.content.crosswalk.CrosswalkMode`, can be one of `SINGLE`, `MULTIPLE`, `SINGLE_AND_MULTIPLE`. The value is case-insensitive. When omitted or blank it defaults to `SINGLE_AND_MULTIPLE`. The result contains the formats having the requested molteplicity plus those declared `SINGLE_AND_MULTIPLE`; so `SINGLE` returns `SINGLE` and `SINGLE_AND_MULTIPLE` formats, while `SINGLE_AND_MULTIPLE` returns only the `SINGLE_AND_MULTIPLE` ones.

Only the formats the current user is authorized to use are returned.

Return codes:
* 200 OK - if the operation succeed
* 400 Bad Request - if the molteplicity parameter is invalid
