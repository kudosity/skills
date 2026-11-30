---
name: kudosity-contacts-lists
description: "Create contact lists and manage their members on the Kudosity platform. Use when creating a contact list, adding, updating or removing recipients, bulk-importing contacts from a CSV, reading a list's members, checking whether phone numbers are valid, opting a contact out or unsubscribing them, or preparing an audience for a bulk SMS campaign. Also use when syncing, merging, splitting, de-duplicating or cleaning up contact lists, including contacts that arrive from another system such as Shopify, Klaviyo or a CRM."
metadata:
  author: Kudosity
  version: 0.3.2
  category: Audience
  tags: contacts, lists, audience, opt-out, unsubscribe, bulk-import, csv, compliance, sync, dedupe, list-cleaning, number-validation
  related:
    - kudosity-setup
    - kudosity-sms
---

# Contact Lists & Contacts

Lists are how you send to many recipients at once. All list and contact operations are on the **V1 API**.

## Authentication

V1 uses **HTTP Basic**, not the `x-api-key` header the V2 endpoints use:

- Header: `Authorization: Basic {base64(KUDOSITY_API_KEY:KUDOSITY_API_SECRET)}` — `curl -u` does this for you
- **Both** `KUDOSITY_API_KEY` and `KUDOSITY_API_SECRET` are required. V1 will not accept the key alone.
- Credentials come from the Kudosity dashboard under **Developers → API Settings**

- **Base URL**: `https://api.transmitsms.com`
- **Content-Type**: `application/x-www-form-urlencoded` — form fields, not JSON. A JSON body is answered with a misleading `NO_ACCESS` "You do not have access to this campaign".

**Check `error.code` in the body, not just the HTTP status.** Every response carries `error.code`; `SUCCESS` means it worked. Rejected adds come back as `400`, but `get-contact`, `edit-list-member` and `delete-from-list` answer `200` with `NOT_FOUND` inside when the contact isn't there.

## Create a list

**Endpoint:** `POST /add-list.json`

- `name` (string, required) — a unique name for the list
- `field_1` … `field_10` (optional) — custom field names. `firstname` and `lastname` exist by default.

```bash
curl -s -X POST "https://api.transmitsms.com/add-list.json" \
  -u "${KUDOSITY_API_KEY}:${KUDOSITY_API_SECRET}" \
  -H "User-Agent: kudosity-skills/0.3.2" \
  -d "name=My Campaign List&field_1=email&field_2=postcode"
```

The response returns the list `id`. Keep it — everything below needs it.

## Add one contact

**Endpoint:** `POST /add-to-list.json`

- `list_id` (integer, required)
- `msisdn` (string, required) — the number, digits only. International format (`61491570156`), or local format together with `countrycode`
- `countrycode` (optional) — 2-letter ISO code. **Send it only with a local-format number** — see the warning below
- `first_name`, `last_name`, `field_1` … `field_10` (optional)

```bash
curl -s -X POST "https://api.transmitsms.com/add-to-list.json" \
  -u "${KUDOSITY_API_KEY}:${KUDOSITY_API_SECRET}" \
  -H "User-Agent: kudosity-skills/0.3.2" \
  -d "list_id=4213644&msisdn=0491570156&countrycode=AU&first_name=John&last_name=Doe&field_1=john@example.com"
```

```json
{ "list_id": 4213644, "msisdn": 61491570156, "first_name": "John", "last_name": "Doe",
  "created_at": "2026-11-30 00:26:21", "status": "active", "country": "AU",
  "fields": { "email": "john@example.com" }, "error": { "code": "SUCCESS", "description": "OK" } }
```

`country` is worked out from the number. It is the simplest way to tell which country a contact belongs to.

### When the add is rejected

A rejected add returns HTTP `400`. Most rejections are normal in a sync, not failures:

| `error.code` | Meaning | What to do |
|---|---|---|
| `KEY_EXISTS` | The number is already on this list, as an active or an opted-out contact | Skip it, or update it with `edit-list-member.json` |
| `OPTOUT` | The number has opted out | Skip it. Do not look for a way round it |
| `BAD_MOBILE_COUNTRY` | The country can't be worked out: a local-format number with no `countrycode`, or a country code that doesn't exist | Add the right `countrycode`, or drop the number |
| `FIELD_INVALID` | Not a usable number: spaces, letters, punctuation, or too short | Strip everything but digits and try again; if it still fails, drop it |
| `FIELD_EMPTY` | `msisdn` is missing | Fix the request |

**An existing contact is rejected with `KEY_EXISTS`, not updated and not silently ignored.** Treat it as "already there".

An opt-out reaches further than the list it was made on: a number opted out on one list can be refused with `OPTOUT` when you add it to a different list.

> ⚠️ **A `countrycode` that doesn't match an international number silently changes the number.** `msisdn=61491570158&countrycode=US` is stored as `161491570158`, a different number, and returns `SUCCESS`. Pass `countrycode` only when the number is in local format.

**The add does not check that a number is real.** A correctly formatted landline or made-up number is accepted. To screen numbers first, see [Check a number before adding it](#check-a-number-before-adding-it).

### Add a contact, or update it if it's already there

There is no single "add or update" call. Add first, and update when the answer is `KEY_EXISTS`:

```bash
DATA="list_id=4213644&msisdn=61491570156&first_name=John&field_1=john@example.com"

RESULT=$(curl -s -X POST "https://api.transmitsms.com/add-to-list.json" \
  -u "${KUDOSITY_API_KEY}:${KUDOSITY_API_SECRET}" \
  -H "User-Agent: kudosity-skills/0.3.2" -d "$DATA")

if echo "$RESULT" | grep -q '"code":"KEY_EXISTS"'; then
  curl -s -X POST "https://api.transmitsms.com/edit-list-member.json" \
    -u "${KUDOSITY_API_KEY}:${KUDOSITY_API_SECRET}" \
    -H "User-Agent: kudosity-skills/0.3.2" -d "$DATA"
fi
```

`edit-list-member.json` takes the same fields as the add. It answers `NOT_FOUND` if the number isn't on that list.

## Check a number before adding it

**Endpoint:** `POST /format-number.json`

- `msisdn` (required) — the number as you have it; spaces and punctuation are fine
- `countrycode` (**required**) — 2-letter ISO code of the country the number should belong to

```bash
curl -s -X POST "https://api.transmitsms.com/format-number.json" \
  -u "${KUDOSITY_API_KEY}:${KUDOSITY_API_SECRET}" \
  -H "User-Agent: kudosity-skills/0.3.2" \
  -d "msisdn=0491 570 156&countrycode=AU"
```

```json
{ "number": { "countrycode": 61, "nationalnumber": 491570156, "international": 61491570156,
              "type": 1, "isValid": true },
  "error": { "code": "SUCCESS", "description": "OK" } }
```

| `type` | Meaning |
|---|---|
| `1` | Mobile |
| `0` | Landline — valid, but it can't receive SMS |
| `2` | Landline or mobile. Returned for US numbers, where the two can't be told apart |
| `10` | Invalid. `isValid` is `false` |

Use `international` as the `msisdn` when you add the contact. Keep `type` `1` (and `2` for the US), and drop `10`.

Two limits:

- **It checks the number's format, not whether it is in service.** A correctly formatted number that was never issued, or has been disconnected, still passes. Those only show up later as undelivered messages.
- **You have to know the country.** An international number checked against the wrong `countrycode` comes back `isValid: false`.

## Read a list and its members

**Endpoint:** `POST /get-list.json`

- `list_id` (required)
- `members` — `active`, `inactive` (opted-out and deleted contacts) or `none` (no contacts, counts only). Leave it out to get every contact
- `page` — page number, starting at 1
- `max` — contacts per page

```bash
curl -s -X POST "https://api.transmitsms.com/get-list.json" \
  -u "${KUDOSITY_API_KEY}:${KUDOSITY_API_SECRET}" \
  -H "User-Agent: kudosity-skills/0.3.2" \
  -d "list_id=4213644&members=active&page=1&max=100"
```

```json
{ "page": { "count": 3, "number": 1 }, "members_total": 5, "members_active": 4,
  "id": 4213644, "name": "My Campaign List", "fields": { "field_1": "email" },
  "members": [
    { "list_id": 4213644, "msisdn": 61491570157, "first_name": "Ann", "last_name": "",
      "created_at": "2026-11-30 00:26:21", "status": "active", "country": "AU",
      "fields": { "email": "ann@example.com" } }
  ],
  "error": { "code": "SUCCESS", "description": "OK" } }
```

- **`page.count` is the number of pages.** Request `page=1` to `page=page.count`. A page past the end returns `SUCCESS` with no `members` key at all, so don't loop until an empty array.
- **`status`** is `active`, `opt-out` or `deleted`.
- **`members=none`** is the cheap way to get `members_active` and `members_total` without downloading contacts.
- For one contact, `POST /get-contact.json` with `list_id` and `msisdn` returns the same contact object, or `NOT_FOUND`.

## Bulk import from a CSV

**Endpoint:** `POST /add-contacts-bulk.json`

Either `list_id` (add to an existing list) **or** `name` (create a new list and return its ID) is required.

- `file_url` — a **direct** URL to the CSV. Not a redirect, not a local path. The file must have a column headed `mobile`. Basic auth in the URL is supported: `https://user:pass@host/file.csv`
- `countrycode` (optional) — formats numbers on import
- `field_n` (optional) — create or map a custom field. CSV headers matching a custom field name map automatically: a column headed `email` maps to `field_1=email`.

Expected CSV shape — **the column order matters**:

```csv
Firstname,Lastname,Mobile,"Custom Field 1"
Jane,Doe,61412345678,10.44
```

Only `Mobile` is strictly required.

```bash
curl -s -X POST "https://api.transmitsms.com/add-contacts-bulk.json" \
  -u "${KUDOSITY_API_KEY}:${KUDOSITY_API_SECRET}" \
  -H "User-Agent: kudosity-skills/0.3.2" \
  -d "list_id=4213644&file_url=https://example.com/contacts.csv&countrycode=AU&field_1=email"
```

> ⚠️ **`200` does not mean the contacts were imported.** It means the request reached the server, nothing more. There is no error returned if the import itself fails — a bad `file_url` yields a list ID that is then silently deleted.
>
> **You must poll `add-contacts-bulk-progress.json` to find out what happened.**

Unlike single-contact adds, **bulk import updates existing contacts** rather than rejecting them. That makes it the better tool for a large move or merge: one request instead of thousands, and the progress report counts duplicates and opt-outs for you.

## Check import progress

**Endpoint:** `POST /add-contacts-bulk-progress.json` — `list_id` required.

Lists over 50,000 contacts take a while. This is also the only way to see import errors.

```bash
curl -s -X POST "https://api.transmitsms.com/add-contacts-bulk-progress.json" \
  -u "${KUDOSITY_API_KEY}:${KUDOSITY_API_SECRET}" \
  -d "list_id=4213644"
```

```json
{ "list_id": 4214121, "status": "completed", "importlength": 2, "completed": 2,
  "duplicates": 0, "skipped": 0, "optout": 0, "imported": 2 }
```

| Field | Meaning |
|---|---|
| `status` | `completed`, `in progress` or `failed` |
| `importlength` | Total rows in the file, **including invalid numbers** |
| `completed` | Rows processed — equals `importlength` when done |
| `imported` | Rows actually added |
| `duplicates` | Matched an existing contact; only the first is kept |
| `skipped` | Blank rows, invalid numbers, or a blank `mobile` cell |
| `optout` | Already opted out — **not imported** |

`imported` is usually lower than `importlength`. Report `imported` to the user, not the file's row count, and surface `skipped` — that's where a malformed export shows up.

## Opt a contact out

**Endpoint:** `POST /optout-list-member.json`

- `msisdn` (required) — E.164
- `list_id` — the list to opt out of. **`0` opts out of every list.**

```bash
curl -s -X POST "https://api.transmitsms.com/optout-list-member.json" \
  -u "${KUDOSITY_API_KEY}:${KUDOSITY_API_SECRET}" \
  -H "User-Agent: kudosity-skills/0.3.2" \
  -d "list_id=4213644&msisdn=61491570156"
```

Returns `list_ids` — every list the contact was opted out of. The contact stays on the list with `status` `opt-out`, and later adds of that number are refused with `OPTOUT`.

> 📘 **Global Opt Out changes the blast radius.** If GOO is switched on for the account, opting out of a *single* list opts the contact out of **all** lists and adds them to the GOO list. Check the returned `list_ids` rather than assuming the scope you asked for is the scope you got.

**Opt-out is not the same as removal.** Opting out is the compliance action and it persists — a later bulk import will not resurrect an opted-out contact, it counts them under `optout`. Deleting a contact removes that record; it does not record consent withdrawal.

If you send marketing, an unsubscribe method is a legal requirement. See Kudosity's [Anti-Spam Policy](https://help.kudosity.com/s/article/44001077041-anti-spam-policy). To put an opt-out link in a message, use `[opt-out-link]` (V2) or `[unsub-reply-link]` (V1) — see `kudosity-sms`.

## Remove a contact

**Endpoint:** `POST /delete-from-list.json`

- `msisdn` (required), `list_id` (**`0` removes from all lists**), `countrycode` (optional)

```bash
curl -s -X POST "https://api.transmitsms.com/delete-from-list.json" \
  -u "${KUDOSITY_API_KEY}:${KUDOSITY_API_SECRET}" \
  -H "User-Agent: kudosity-skills/0.3.2" \
  -d "list_id=4213644&msisdn=61491570156"
```

Use opt-out, not delete, when a recipient asks to stop hearing from you. A deleted contact can be added again; an opted-out one can't.

## Sync or tidy lists from another system

Contacts often arrive from somewhere else — a Shopify store, Klaviyo, a CRM — and end up spread across lists that need merging, splitting by country, de-duplicating or cleaning. The steps are the same each time:

1. **Read the source lists.** Page through `get-list.json` with `members=active`. Each contact carries `msisdn`, names, custom `fields` and `country`.
2. **Collect the opt-outs first.** Read `members=inactive` from every source list and keep the numbers whose `status` is `opt-out`. They must never be added to a target list. A `deleted` contact is not an opt-out.
3. **Clean each number.** Strip everything but digits. To screen out landlines and invalid numbers, run it through `format-number.json`.
4. **Choose the target list.** To split by country, use the contact's `country` field rather than guessing from the digits.
5. **Add.** Call `add-to-list.json` with the number in international format and **no** `countrycode`. Count `KEY_EXISTS` as "already there" and `OPTOUT` as "opted out" — neither is a failure. Record `BAD_MOBILE_COUNTRY` and `FIELD_INVALID` with the number, so a person can review them.
6. **Make it safe to run again.** A second run should add nothing and report everything as already there. Remove a contact from its source list only after the add has returned `SUCCESS` or `KEY_EXISTS`.
7. **Report four numbers:** added, already there, opted out, and invalid.

For more than a few thousand contacts, write them to a CSV and use [bulk import](#bulk-import-from-a-csv) instead of single adds.

Things that go wrong:

- **Sending `countrycode` with every add.** With numbers already in international format, a wrong code rewrites the number.
- **Treating a `400` as a crash.** In a sync, most `400`s are `KEY_EXISTS`.
- **Deleting where an opt-out is meant.** Deleting forgets the contact. Only an opt-out stops them being added again.
- **Expecting the add to catch fake numbers.** It accepts any correctly formatted number.

## Other list operations

| Task | Endpoint |
|---|---|
| Get all lists | `GET /get-lists.json` — paged with `page` and `max` |
| Add a custom field to a list | `POST /add-field-to-list.json` |
| Delete a list | `POST /remove-list.json` |

## Notes

- A list holds up to **10 custom fields** beyond the default firstname and lastname.
- Country codes: Australia `AU`, New Zealand `NZ`, United Kingdom `GB`, United States `US`.
- Number formats: AU local `0491570156` → `61491570156`; NZ `0212670129` → `64212670129`; GB `0750017696` → `44750017696`; US `2513551145` → `12513551145`.
- For local-format numbers, pass `countrycode` rather than adding the prefix yourself. For numbers already in international format, leave `countrycode` out.

## Related

- `kudosity-sms` — sending to a `list_id`, and opt-out link parameters
- `kudosity-webhooks` — the `OPT_OUT` event, for opt-outs that happen by reply or link rather than through this API
