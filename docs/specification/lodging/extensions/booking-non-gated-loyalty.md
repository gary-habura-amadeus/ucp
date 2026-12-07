<!--
   Copyright 2026 UCP Authors

   Licensed under the Apache License, Version 2.0 (the "License");
   you may not use this file except in compliance with the License.
   You may obtain a copy of the License at

       http://www.apache.org/licenses/LICENSE-2.0

   Unless required by applicable law or agreed to in writing, software
   distributed under the License is distributed on an "AS IS" BASIS,
   WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
   See the License for the specific language governing permissions and
   limitations under the License.
-->

# Booking Non-Gated Loyalty Extension

## Overview

The Booking Non-Gated Loyalty extension composes `dev.ucp.lodging.booking` with
non-gating loyalty member ID capture semantics.

Platforms submit membership credentials in extension-defined
`context.membership[]` entries. Successful capture is silent. If a submitted
member ID is malformed for the specified program, the Business MAY return a
message error.

This extension does not define completion-gating behavior.

## Discovery

Businesses advertise support in profile metadata:

For program discovery, the capability metadata **MAY** include
`accepted_programs`.

- `accepted_programs` is an array of objects.
- Each object **MUST** include:
  - `program`: reverse-domain loyalty program key.
  - `name`: human-readable program name for display.
- Platforms **SHOULD** use `accepted_programs` to render selectable program
  options and **SHOULD** submit only listed program keys.
- Businesses **MAY** ignore unlisted programs silently; unlisted programs
  **MUST NOT** independently block completion.

<!-- ucp:example schema=profile def=business_schema extract=$.ucp.capabilities target=$.ucp.capabilities -->
```json
{
  "ucp": {
    "version": "{{ ucp_version }}",
    "capabilities": {
      "dev.ucp.lodging.booking_non_gated_loyalty": [
        {
          "version": "{{ ucp_version }}",
          "extends": [
            "dev.ucp.lodging.booking"
          ],
          "spec": "https://ucp.dev/{{ ucp_version }}/specification/lodging/extensions/booking-non-gated-loyalty",
          "schema": "https://ucp.dev/{{ ucp_version }}/schemas/lodging/booking_non_gated_loyalty.json",
          "accepted_programs": [
            {
              "program": "com.example.hotel.loyalty",
              "name": "Example Hotel Rewards"
            },
            {
              "program": "com.partner.travel.points",
              "name": "Partner Travel Points"
            }
          ]
        }
      ]
    }
  }
}
```

## Schema

{{ extension_schema_fields('booking_non_gated_loyalty.json#/$defs/dev.ucp.lodging.booking', 'lodging/extensions/booking-non-gated-loyalty') }}

## Behavior

### Membership capture

- Platform MAY submit loyalty membership credentials in `context.membership[]`.
- Each membership entry MUST contain `program` (reverse-domain key) and
  `member_id`.
- Businesses MAY validate format during booking, or defer validation to later
  processing.
- For accepted capture input, Business SHOULD silently accept (no dedicated
  success payload is required).

### Error signaling

If `member_id` is malformed for a submitted `program`, Business MAY return:

- `type: "error"`
- `code: "loyalty_member_id_invalid_format"`
- `path` targeting the specific entry, for example
  `$.context.membership[0]`

Malformed-member-id errors MUST NOT independently block progression to
`ready_for_complete` or successful completion.

## Examples

### Update request with membership capture

<!-- ucp:example schema=lodging/booking_non_gated_loyalty def=dev.ucp.lodging.booking op=update direction=request -->
```json
{
  "id": "bkg_123",
  "property": {
    "id": "prop_01"
  },
  "stays": [
    {
      "id": "stay_01",
      "accommodation_type": { "id": "room_king" },
      "rate_plan": { "id": "rate_flex" },
      "stay_dates": {
        "check_in": "2026-12-20",
        "check_out": "2026-12-22"
      },
      "occupancy": { "adults": 1 }
    }
  ],
  "context": {
    "membership": [
      {
        "program": "com.example.hotel.loyalty",
        "member_id": "A12345678"
      }
    ]
  }
}
```

### Response for malformed member ID

<!-- ucp:example schema=lodging/booking_non_gated_loyalty def=dev.ucp.lodging.booking op=read -->
```json
{
  "messages": [
    {
      "type": "error",
      "code": "loyalty_member_id_invalid_format",
      "content": "The membership ID format is not valid for this program and was not recorded.",
      "path": "$.context.membership[0]"
    }
  ]
}
```
