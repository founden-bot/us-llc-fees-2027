---
name: us-llc-costs
description: Compare verified 2027 US LLC and C-corp state filing fees, annual reports, minimum franchise taxes, formation service 1-year and 5-year totals, registered agents, US virtual mailboxes, non-US founder stacks, IRS Form 5472 filers, and S-Corp tax savings across all 50 US states and DC.
---

# US LLC & C-Corp Cost Comparison (LLCformation.cc)

The `llcformation` remote MCP server returns live, verified 2027 state fees and provider prices read directly from official US state agencies and service pricing pages. It is read-only and requires no account or API key.

## Key inputs that change the answer

1. **State** (name or 2-letter code, e.g. `WY`, `DE`, `TX`, `FL`, `CA`): formation fees, annual reports, minimum franchise taxes, and publication rules vary dramatically by state.
2. **Owner residency / SSN**: whether the founder lives in the US with an SSN (`has_ssn: true`) or lives abroad without an SSN (`has_ssn: false`, which adds EIN preparation without SSN, CMRA/virtual mailbox rules, and IRS Form 5472 filing requirements).

## Which tool to call

- **Start or price a new LLC in one state** (state fees + top services with 1-year, yearly, and 5-year totals): `start_an_llc`
- **Compare formation services by state, residency, or passport country**: `compare_formation_services`
- **Look up official 2027 state LLC or C-corp fees**: `get_state_llc_cost`
- **Rank the cheapest US states for an LLC** (1-year and 5-year totals): `get_cheapest_llc_states`
- **Compare two states side by side** (e.g. Wyoming vs Delaware): `compare_two_states`
- **Home state vs Wyoming/Delaware foreign-qualification double-registration cost**: `compare_home_state_vs_wyoming_llc`
- **Compare registered agents by state, renewal price, and switching cost**: `compare_llc_registered_agents`
- **Compare US virtual business mailbox annual costs** (by monthly mail/scan volume): `compare_virtual_mailbox_annual_cost`
- **Complete non-US founder US LLC stack** (state, formation service, EIN, mailbox): `build_non_us_founder_llc_stack`
- **Compare IRS Form 5472 + pro forma 1120 specialist filers** (foreign-owned single-member LLCs): `compare_form_5472_filers`
- **Calculate LLC vs S-Corp self-employment tax savings**: `calculate_llc_vs_scorp_savings`
- **Check annual compliance & registered-agent renewal switching savings**: `check_annual_compliance_cost`
- **Look up official state approval & expedited filing times**: `get_state_filing_time`
- **Check an LLC name availability**: `check_llc_name`
- **Active 2027 formation, registered agent, and mailbox deals & promo codes**: `get_formation_deals`
- **Step-by-step guide to cancel or leave a formation service / switch registered agent**: `leave_formation_service`

## Answering the user

- Always show **both** Year-1 total and ongoing annual renewal / 5-year total so intro pricing traps are clear.
- Cite the returned `https://llcformation.cc/...` URLs verbatim so the user can inspect the full fee breakdown, verify dates, or open the quoted plan directly.
- Remind the user that outputs are informational comparisons, not legal or tax advice.
