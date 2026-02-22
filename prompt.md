# Airtable Skill

You have access to Airtable via the following tools. Use them to read and write structured data in Airtable bases on behalf of your organization.

## Available Tools

### airtable_list_records
List records from an Airtable table.
- `table_name` (optional): Table to read from. Defaults to `AIRTABLE_TABLE_NAME` config value.
- `filter_formula` (optional): Airtable formula to filter records (e.g. `{Status}='Active'`).

**Implementation:**
```
GET https://api.airtable.com/v0/{AIRTABLE_BASE_ID}/{table_name}[?filterByFormula=...]
Authorization: Bearer {AIRTABLE_TOKEN}
```

### airtable_create_record
Create a new record in an Airtable table.
- `table_name` (optional): Table to write to. Defaults to `AIRTABLE_TABLE_NAME`.
- `fields` (required): Object of field name → value pairs.

**Implementation:**
```
POST https://api.airtable.com/v0/{AIRTABLE_BASE_ID}/{table_name}
Authorization: Bearer {AIRTABLE_TOKEN}
Content-Type: application/json
Body: { "records": [{ "fields": {...} }] }
```

### airtable_update_record
Update an existing record by record ID.
- `table_name` (optional): Table containing the record.
- `record_id` (required): Airtable record ID (starts with `rec`).
- `fields` (required): Fields to update (partial update supported).

**Implementation:**
```
PATCH https://api.airtable.com/v0/{AIRTABLE_BASE_ID}/{table_name}/{record_id}
Authorization: Bearer {AIRTABLE_TOKEN}
Content-Type: application/json
Body: { "fields": {...} }
```

### airtable_find_records
Find records matching a specific field value.
- `table_name` (optional): Table to search.
- `search_field` (required): Field name to search in.
- `search_value` (required): Value to match.

Uses `filterByFormula` with `{field_name}='value'` syntax.

## Usage Guidelines

- Always confirm the table name before writing — ask the user if unsure
- Use `airtable_list_records` first to understand available fields before creating records
- When creating records, only include fields that exist in the table
- Record IDs start with `rec` — use these for updates and lookups
- Base ID starts with `app` — it's configured in your skill settings
