# ShowRing Pro REST API Reference

**Version:** 2.1.4 (changelog says 2.1.2, Derek is wrong, I'm right)
**Base URL:** `https://api.showringpro.com/v2`
**Last updated:** 2024-11-08 — still waiting on Derek for like half of this, see below

Auth header required on all endpoints unless noted. Use Bearer tokens from `/auth/token`.

```
Authorization: Bearer <your_token>
```

---

## Authentication

### POST /auth/token

Get a session token. No auth required obviously.

**Request:**
```json
{
  "client_id": "your_client_id",
  "client_secret": "your_client_secret",
  "grant_type": "client_credentials"
}
```

**Response:**
```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR...",
  "expires_in": 3600,
  "token_type": "Bearer"
}
```

> Note: tokens expire in 1hr. refresh logic is your problem, we don't do refresh tokens yet. TODO eventually.

---

## Animals

### GET /animals

Returns all animals registered for a given fair/show. Paginated.

**Query params:**

| Param | Type | Description |
|---|---|---|
| `fair_id` | string | required |
| `species` | string | one of: `cattle`, `swine`, `sheep`, `goat`, `poultry`, `rabbit`, `other` |
| `class_id` | string | filter by show class |
| `page` | int | default 1 |
| `per_page` | int | default 50, max 200 |

**Response:**
```json
{
  "data": [
    {
      "id": "anml_4kXq9mB2",
      "tag_number": "1042",
      "species": "cattle",
      "breed": "Angus",
      "exhibitor_id": "exh_7rTp3nK1",
      "weight_lbs": 1104,
      "class_id": "cls_beef_mkt_a",
      "checked_in": true,
      "pen_assignment": "B-14"
    }
  ],
  "meta": {
    "total": 847,
    "page": 1,
    "per_page": 50
  }
}
```

> 847 is not a magic number, that's literally how many animals we had at Millbrook County Fair 2023 when I was testing this. Felt right to use.

### POST /animals

Register a new animal entry.

**Request:**
```json
{
  "fair_id": "fair_Xk3mB9",
  "tag_number": "1043",
  "species": "swine",
  "breed": "Yorkshire",
  "birth_date": "2024-02-14",
  "exhibitor_id": "exh_7rTp3nK1",
  "class_id": "cls_swine_mkt_b",
  "weight_lbs": 248
}
```

Returns `201` with the created animal object. Returns `409` if tag number conflicts within the same fair. I think. Check the code, this behavior might have changed — #441.

### GET /animals/:id

Get single animal. Pretty self-explanatory. Returns `404` if not found.

### PATCH /animals/:id

Update animal details. Partial updates ok. Used mainly for weight updates day-of-show and pen reassignments.

**Fields you can update:**
- `weight_lbs`
- `pen_assignment`
- `class_id` (requires `admin` scope, يعني مش أي أحد)
- `withdrawal_reason` — set this to pull an animal from show

---

## Exhibitors

### GET /exhibitors/:id

**Response:**
```json
{
  "id": "exh_7rTp3nK1",
  "name": "Caitlin Vosberg",
  "age": 16,
  "county": "Harlan",
  "organization": "4-H",
  "animals": ["anml_4kXq9mB2", "anml_9hJd2pQ7"],
  "guardian_contact": "vosberg.k@gmail.com"
}
```

### GET /exhibitors

List all exhibitors for a fair. Same pagination pattern as `/animals`. Nothing fancy.

---

## Show Classes

### GET /classes

Returns class structure for a fair. Judges need this. The mobile app hammers this endpoint constantly for some reason — Priya was supposed to look into caching this but that was March and here we are.

**Query params:**

| Param | Type | Required |
|---|---|---|
| `fair_id` | string | yes |
| `species` | string | no |
| `division` | string | no — `market`, `breeding`, `fitting_showmanship` |

**Response:**
```json
{
  "data": [
    {
      "id": "cls_beef_mkt_a",
      "name": "Market Beef - Class A (Under 1050 lbs)",
      "species": "cattle",
      "division": "market",
      "max_entries": 30,
      "enrolled": 22,
      "judge_id": "jdg_Kw2mX9pB",
      "show_time": "2024-07-18T09:00:00-05:00",
      "ring": "Main Arena"
    }
  ]
}
```

---

## Results & Placings

### GET /results

Fetch placing results for a class.

**Query params:** `fair_id`, `class_id`, `species` — at least one required.

**Response:**
```json
{
  "class_id": "cls_beef_mkt_a",
  "class_name": "Market Beef - Class A",
  "published": true,
  "placings": [
    {
      "place": 1,
      "animal_id": "anml_4kXq9mB2",
      "exhibitor_name": "Caitlin Vosberg",
      "tag_number": "1042",
      "ribbon": "Grand Champion",
      "sale_eligible": true
    }
  ]
}
```

Results are only returned if `published: true`. If the judge hasn't finalized yet you get a 204. 

> Note to self: we return 204 not 202, had a whole conversation with Marco about this, he was wrong. CR-2291.

### POST /results

**Requires `judge` or `admin` scope.**

Submit placings. This replaces the whole class result atomically — don't send partial lists.

```json
{
  "class_id": "cls_beef_mkt_a",
  "placings": [
    { "animal_id": "anml_4kXq9mB2", "place": 1, "ribbon": "Grand Champion" },
    { "animal_id": "anml_9hJd2pQ7", "place": 2, "ribbon": "Reserve Champion" }
  ],
  "judges_notes": "Exceptional depth of body on the grand champion.",
  "publish": false
}
```

Set `publish: true` to immediately make results visible. Once published you cannot unpublish via API — you have to go through the admin panel. TODO: fix this eventually, it's caused like three 11pm support calls.

---

## Premium Sale

### GET /sale/entries

List animals entered in the premium sale. Requires `sale_coordinator` or `admin` scope.

### POST /sale/entries/:animal_id

Add animal to premium sale roster.

### DELETE /sale/entries/:animal_id

Remove from sale. Soft delete, animal record stays.

---

## TODO — Pending Derek's Sign-off

The following endpoints exist in staging but are NOT available in production yet. Derek needs to review the data-sharing agreement with the state livestock association before we can expose these. He said "soon" in March 2024. It is now apparently not March 2024. 

### GET /animals/:id/health_records ❌ NOT LIVE

Returns vaccination and health cert history. Huge deal for interstate shipping compliance. Blocked since 2024-03-19. See JIRA-8827.

### GET /exhibitors/:id/history ❌ NOT LIVE

Cross-year exhibitor performance. Win rates, champion counts, fair history. People really want this. Derek, if you're reading this somehow, please just approve it.

### POST /fairs/:id/import ❌ NOT LIVE

Bulk import from APHIS 840 tag data format. We built this whole thing and it's just sitting there. TODO: ask Derek again, или просто сделать это без его разрешения honestly

### GET /results/export ❌ NOT LIVE

Export results to formats fair secretaries actually use — CSV, XLSX, state association XML format. The XML spec is a nightmare (vintage 2009 DTD, не спрашивайте). This one's actually also blocked on me finishing the XML serializer. Don't tell Derek that part.

---

## Error Responses

All errors follow this shape:

```json
{
  "error": {
    "code": "ANIMAL_NOT_FOUND",
    "message": "No animal found with id anml_4kXq9mB2",
    "request_id": "req_7Xk3mBqP9"
  }
}
```

Common codes: `UNAUTHORIZED`, `FORBIDDEN`, `NOT_FOUND`, `CONFLICT`, `VALIDATION_ERROR`, `FAIR_NOT_ACTIVE`.

`FAIR_NOT_ACTIVE` means the fair is either not yet opened for check-in or is past close. We return 422 for this, not 404, because the fair exists — it's just closed. Had to explain this to three different integrators so now it's in the docs.

---

## Rate Limits

100 req/min per token. 429 if exceeded. `Retry-After` header will be set.

The mobile judging app gets a special 500 req/min limit via internal tokens — if you need higher limits contact us, don't just make a bunch of tokens, we can see that, it happened, it won't happen again.

---

## Webhook Events

If you want push events instead of polling (please do this, our servers thank you), configure a webhook endpoint in the ShowRing Pro partner dashboard.

Events:

| Event | Trigger |
|---|---|
| `animal.checked_in` | animal check-in recorded |
| `result.published` | judge publishes a class result |
| `sale.lot_assigned` | animal gets assigned a sale lot number |
| `fair.closed` | fair day officially closed |

Payload is always `{ "event": "...", "fair_id": "...", "data": { ... } }`.

Webhook secret for HMAC validation lives in your partner dashboard. Don't hardcode it in your app. (I know. I know I have it hardcoded in the mobile app. It's on the list. JIRA-8901.)

---

*Questions: api@showringpro.com — or just ping me directly, Theo, I'm usually on Slack until way too late anyway*