## Create submission

Submits a new Notice to the chillingeffects system via JSON-encoded parameters.

**Method**: `POST`

**Endpoint**: `/submissions`

### Request

| Field      | Type       | Notes
| ---        | ---        | ---
| submission | Submission | Required

**Submission**

| Field         | Type     | Notes
| ---           | ---      | ---
| title         | string   | Required
| subject       | string   |
| date_received | string   | Any parsable time value, e.g. "2013-05-21", "2013-05-21 10:01:01 -04:00"
| source        | string   | How did you receive this notice - mail? online form?
| category_ids  | [int]    | An array of integers representing category ids
| tag_list      | string   | Comma separated tags, spaces are OK. Automatically lowercased.
| works         | [Work]   |
| entities      | [Entity] |

**Work**

| Field           | Type     | Description
| ---             | ---      | ---
| url             | string   | Required, the url of the original work
| kind            | string   | Book, movie, video, etc.
| description     | string   | Description of the work, which may include the copyright holder information
| infringing_urls | [string] | List of urls which infringe on the work

**Entity**

| Field          | Type   | Description
| ---            | ---    | ---
| name           | string | Required
| kind           | string | one of "organization" or "individual"
| role           | string | one of "principal", "agent", "recipient", "submitter" or "target". "recipient" and "submitter" are displayed on the chillingeffects website.
| address_line_1 | string |
| address_line_2 | string |
| city           | string |
| state          | string |
| country_code   | string | A two-digit ISO country code
| phone          | string |
| email          | string |
| url            | string |

### Example Request

```
curl -H "Accept: application/json" -H "Content-type: application/json" 'http://localhost:3000/submissions/' -d '{
  "submission": {
    "title": "DMCA (Copyright) Complaint to Google",
    "subject": "Infringement Notfication via Blogger Complaint",
    "date_received": "2013-05-23",
    "source": "Online form",
    "category_ids": [19, 27, 556],
    "tag_list": "movies, disney, youtube",
    "works": [
      {
        "url": "http://disney.com/lion_king.mp4",
        "description": "Lion King Video",
        "infringing_urls": [
          "http://youtube.com/bad_url_1",
          "http://youtube.com/bad_url_2",
          "http://youtube.com/bad_url_3",
          "http://youtube.com/bad_url_4",
          "http://youtube.com/bad_url_5",
        ],
      }
    ],
    "entities": [
      { 
        "name": "Google",
        "kind": "organization",
        "role": "recipient",
        "address_line_1": "1600 Amphitheatre Parkway",
        "city": "Mountain View",
        "state": "CA",
        "zip": "94043",
        "country_code": "US"
      },
      { 
        "name": "Joe Lawyer",
        "kind": "individual",
        "role": "submitter",
        "address_line_1": "1234 Anystreet St.",
        "city": "Anytown",
        "state": "CA",
        "zip": "94044",
        "country_code": "US"
      }
    ]
  }
}'
```

### Response

Successful responses will have HTTP status 201 (Created) and include a JSON object as the body with the following attributes:

| Field      | Type   | Description                           |
| ---        | ---    | ---                                   |
| notice_id  | int    | The ID of the created Notice          |
| notice_url | string | An absolute URL to the created Notice |

Unsuccessful responses will have HTTP status 400 (Bad Request) and include a plain-text response body containing an error message.

### Example Response

```
{
  notice_id: 1,
  notice_url: "http://chillingeffects.org/notices/1"
}
```