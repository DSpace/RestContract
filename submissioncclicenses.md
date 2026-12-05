# Submission CC Licenses Endpoints
[Back to the list of all defined endpoints](endpoints.md)

These endpoints support the Creative Commons license step of the submission. The available licenses come from
the CSV file `config/cc-license/cc-legal-tools.csv`, filtered by the `cc.license.classfilter` configuration.
No external Creative Commons service is called.

Labels and descriptions of fields and answers are i18n keys (e.g. `cc-license.commercial.label`), to be
translated by the client. License names and the option labels of the license picker are plain text.

## Main Endpoint
**/api/config/submissioncclicenses**

Returns the available licenses, in this order:
1. the license picker (`picker`), a single list of all licenses that can be selected without questions
2. the Creative Commons licenses with questions, newest version first, so the first one is a sensible default
3. the other licenses (e.g. CC0), in the order of the CSV

License IDs other than `picker` are derived from the row of the license in the CSV (e.g. `license265`).
Clients should take them from this endpoint rather than hardcode them.

```json
{
  "_embedded": {
    "submissioncclicenses": [
      {
        "id": "picker",
        "name": "Select a license",
        "type": "submissioncclicense",
        "fields": [ ... ]
      },
      {
        "id": "license265",
        "name": "Creative Commons License (4.0)",
        "type": "submissioncclicense",
        "fields": [ ... ]
      },
      {
        "id": "license1",
        "name": "Creative Commons License (3.0)",
        "type": "submissioncclicense",
        "fields": [ ... ]
      },
      {
        "id": "license271",
        "name": "CC0 1.0 Universal",
        "type": "submissioncclicense",
        "fields": []
      }
    ]
  },
  "page": {
    "size": 20,
    "totalElements": 4,
    "totalPages": 1,
    "number": 0
  }
}
```

## Single CC License
**/api/config/submissioncclicenses/<:license-id>**

Provides detailed information about a specific license. The fields are the questions to answer before the
license URI can be retrieved. Some licenses have no questions, e.g. CC0:

```json
{
  "id": "license271",
  "name": "CC0 1.0 Universal",
  "type": "submissioncclicense",
  "fields": [],
  "_links": {
    "self": {
      "href": "/api/config/submissioncclicenses/license271"
    }
  }
}
```

The Creative Commons licenses ask whether commercial use and modifications are allowed. Version 3.0 also has a
`jurisdiction` field, with the jurisdictions of the 3.0 licenses in the CSV.

```json
{
  "id": "license265",
  "name": "Creative Commons License (4.0)",
  "type": "submissioncclicense",
  "fields": [
    {
      "id": "commercial",
      "label": "cc-license.commercial.label",
      "description": "cc-license.commercial.hint",
      "enums": [
        {
          "id": "y",
          "label": "cc-license.commercial.option.yes.label",
          "description": "cc-license.commercial.option.yes.hint"
        },
        {
          "id": "n",
          "label": "cc-license.commercial.option.no.label",
          "description": "cc-license.commercial.option.no.hint"
        }
      ]
    },
    {
      "id": "derivatives",
      "label": "cc-license.derivatives.label",
      "description": "cc-license.derivatives.hint",
      "enums": [
        {
          "id": "y",
          "label": "cc-license.derivatives.option.yes.label",
          "description": "cc-license.derivatives.option.yes.hint"
        },
        {
          "id": "sa",
          "label": "cc-license.derivatives.option.sharealike.label",
          "description": "cc-license.derivatives.option.sharealike.hint"
        },
        {
          "id": "n",
          "label": "cc-license.derivatives.option.no.label",
          "description": "cc-license.derivatives.option.no.hint"
        }
      ]
    }
  ],
  "_links": {
    "self": {
      "href": "/api/config/submissioncclicenses/license265"
    }
  }
}
```

### License picker
The license with ID `picker` has a single field, `license`, with one answer per license that can be selected
directly: the six Creative Commons licenses of every available version (from least to most restrictive), followed
by the available public domain tools. Answer IDs have the form `<unit>-<version>[-<jurisdiction>]`. For version 3.0
the configured `cc.license.jurisdiction` is used (e.g. `by-3.0-us`), or the unported licenses when it is not set or
set to `none`. Adding `picker` to `cc.license.classfilter` removes the picker.

```json
{
  "id": "picker",
  "name": "Select a license",
  "type": "submissioncclicense",
  "fields": [
    {
      "id": "license",
      "label": "cc-license.picker.label",
      "description": "cc-license.picker.hint",
      "enums": [
        {
          "id": "by-4.0",
          "label": "CC BY 4.0 (Attribution 4.0 International)",
          "description": "cc-license.picker.option.by.hint"
        },
        {
          "id": "by-sa-4.0",
          "label": "CC BY-SA 4.0 (Attribution-ShareAlike 4.0 International)",
          "description": "cc-license.picker.option.by-sa.hint"
        },
        ...
        {
          "id": "by-nc-nd-3.0-us",
          "label": "CC BY-NC-ND 3.0 US (Attribution-NonCommercial-NoDerivs 3.0 United States)",
          "description": "cc-license.picker.option.by-nc-nd.hint"
        },
        {
          "id": "zero-1.0",
          "label": "CC0 1.0 Universal",
          "description": "cc-license.picker.option.zero.hint"
        }
      ]
    }
  ],
  "_links": {
    "self": {
      "href": "/api/config/submissioncclicenses/picker"
    }
  }
}
```

Response codes:
* 200 OK - if the operation succeeded
* 401 Unauthorized - if you are not logged in
* 404 Not found - if the license doesn't exist or is excluded by `cc.license.classfilter`

## Search CC License
**/api/config/submissioncclicenseUrls/search/rightsByQuestions**

This endpoint returns the URI of the license that results from the answers to the questions of a license.
Answers are only required if the license has questions.

Parameters:
* `license`: the ID of the license, as returned by `/api/config/submissioncclicenses` (e.g. `license265`, `picker`)
* `answer_<field>`: the answer to a field of that license. `<field>` must be a field ID of the license, and the
  value an enum ID of that field (e.g. `answer_commercial=y&answer_derivatives=sa`, or `answer_license=by-nc-4.0`
  for the license picker)

If the combination of the license and the answers is valid, it returns the license URI:

```json
{
  "url": "https://creativecommons.org/licenses/by-sa/4.0/",
  "type": "submissioncclicenseUrl",
  "_links": {
    "self": {
      "href": "http://localhost:8080/server/api/config/submissioncclicenseUrls/search/rightsByQuestions?license=license265&answer_commercial=y&answer_derivatives=sa"
    }
  }
}
```

Response codes:
* 200 OK - if the operation succeeded
* 400 Bad Request - if an answer is invalid, a required answer is missing, or an answer is given for a field the
  license doesn't have
* 401 Unauthorized - if you are not logged in
* 404 Not found - if the license doesn't exist
