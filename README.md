# Acquill UK Tax
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-etchedy-acquill-uk-tax-04553c9a/badge.svg)](https://www.tensorblock.co/mcp/servers/github-etchedy-acquill-uk-tax-04553c9a)


Search UK tax Acts, HMRC manuals and GOV.UK tax guidance from Claude, ChatGPT or any other AI app that takes MCP connectors. It is free, needs no sign-in or API key, and has no monthly limit.

Address: `https://tax-uk.acquill.com/mcp` (Streamable HTTP)

## What it covers

- Eighteen Acts and five sets of tax regulations, section by section, from legislation.gov.uk.
- HMRC internal manuals, including Business Income, Employment Income, Company Taxation, Capital Gains and the main VAT manuals.
- GOV.UK tax guidance.
- Rates and thresholds from 2024-25, with 2027-28 where announced, each with its source.
- Calculators: corporation tax, income tax, National Insurance, salary or dividend, capital allowances, company cars, directors' loans, company deadlines, penalties and interest, payments on account, capital gains, Stamp Duty Land Tax and VAT registration.

Every result has the official page's address and the date it was read.

## Not covered

- Tribunal and court decisions.
- Other regulations, and Finance Acts other than 2003, 2004, 2007, 2008, 2009 and 2013.
- Land taxes in Scotland and Wales, council tax and business rates.
- Earlier versions of the Acts.

## Add it

- **Claude.** Settings, Connectors, Add custom connector, then paste the address.
- **ChatGPT.** Turn on developer mode in Settings, then create a connector with the address and no authentication.
- **Claude Code.** `claude mcp add --transport http acquill-uk-tax https://tax-uk.acquill.com/mcp`
- **Cursor, VS Code and other MCP apps.** Add a remote server with this JSON:

```json
{ "mcpServers": { "acquill-uk-tax": { "url": "https://tax-uk.acquill.com/mcp" } } }
```

## Tools

| Tool | What it does |
| --- | --- |
| `search_tax` | Search UK tax law and HMRC material. Ask a whole question or give key words; a section ("s 54 ITTOIA 2005") or manual page ("BIM45700") finds it directly. |
| `get_document` | Read a result of search_tax by its ID. Long documents come in windows: continue with next_start_char. To start at a search hit, give its passage_index as passage (the passage before it is included). |
| `get_legislation_section` | The text of one section of a UK tax Act from legislation.gov.uk, e.g. act CTA2009, section 54; act TCGA1992, section 162; act VATA1994, section 24; act CAA2001, section 51A. Schedules look like "Sch 1", such as act FA2009, section "Sch 55" (late filing penalties). Regulations use the regulation number, e.g. act VATREG1995, section 25. |
| `tax_rates` | Dated UK tax rates from GOV.UK: income_tax, scottish_income_tax, dividends, national_insurance, corporation, capital_gains, vat, capital_allowances, company_car, directors_loans, stamp_duty_land_tax, mileage, interest. year is a tax year such as 2026-27; leave empty for the current one. 2027-28 is stored where announced, and says so. |
| `corporation_tax` | Works out UK corporation tax on the taxable total profits of one accounting period: the 19% small profits rate, the 25% main rate and marginal relief (3/200), with the limits shared between associated companies and cut for a short period, and profits split by days where the period crosses 1 April 2023. |
| `income_tax` | Works out one person's UK income tax for 2024-25 to 2027-28: main rates or Scottish rates, the Personal Allowance and its loss above £100,000, the starting rate for savings, the savings and dividend allowances, marriage and blind allowances, and the High Income Child Benefit Charge. Allowances go where they save most tax, as the Act requires. |
| `national_insurance` | Works out UK National Insurance for 2024-25 to 2027-28. For an employee: Class 1 for one weekly or monthly pay period, by category letter. For a director: the annual earnings method on the year's pay, with limits cut for the weeks left when first appointed during the year. For the self-employed: Class 4, and the Class 2 position. |
| `salary_vs_dividend` | Compares ways for an owner-director to take all of a company's profit for a year as salary and dividends: corporation tax, employer and director National Insurance, and income tax, then finds the salary that leaves the most in hand. |
| `capital_allowances` | Works out plant and machinery allowances for one period: annual investment allowance (AIA), full expensing, the 50% and 40% first-year allowances, main and special rate pools at the dated writing-down rates (18%, then 14% from April 2026), cars by CO2, small pools, balancing charges and the pools carried forward. |
| `company_car_benefit` | Works out the taxable benefit of a company car, and of free fuel for private journeys, for one tax year from 2024-25 to 2030-31: the percentage from CO2 and electric range, the diesel supplement, capital contributions, days unavailable and payments for private use, with the tax and the employer's Class 1A. |
| `directors_loan_check` | Checks an overdrawn director's loan account for one accounting period of a close company: the section 455 tax at the rate for the day of each loan (33.75%, or 35.75% from 6 April 2026), when it is due, which repayments count under the 30-day and arrangements ("bed and breakfasting") rules, and when tax can be claimed back. With benefit_tax_year it also works out the taxable benefit of a cheap loan by both methods. |
| `company_deadlines` | Gives a UK company's dates for one accounting period: corporation tax payment, or the instalment dates and amounts for large and very large companies, the CT600 filing date, the Companies House accounts deadline (including first accounts) and the next confirmation statement. |
| `late_penalty_interest` | Estimates penalties and HMRC interest for something late. kind is company_tax_return (CT600), self_assessment (a personal return and its tax), companies_house_accounts, or interest_only. CT600 penalties doubled for filing dates from 1 April 2026. |
| `payments_on_account` | Works out what a person pays on 31 January and 31 July after a tax year: the balancing payment and the two payments on account towards the next year, with the tests that remove them (less than £1,000 owed after tax deducted, or more than 80% of the tax deducted at source). |
| `capital_gains` | Works out capital gains tax for 2024-25 to 2027-28 for an individual, trustees or an estate: the £3,000 exempt amount (£1,500 for most trusts), 10%/20% on most gains before 30 October 2024 and 18%/24% after, Business Asset Disposal Relief at 10%, 14% or 18% up to the lifetime limit, and the 60-day date for UK residential property. |
| `stamp_duty_land_tax` | Works out Stamp Duty Land Tax on one purchase in England or Northern Ireland completed from 23 September 2022: residential rates, first-time buyer relief, the additional dwelling surcharge (3%, then 5% from 31 October 2024), the 2% non-UK resident surcharge, non-residential and mixed rates, and rent on a new lease. |
| `vat_check` | Checks UK VAT for dates from 1 April 2024. check is register (is the £90,000 limit passed, and from when), deregister (£88,000) or flat_rate (VAT due under the Flat Rate Scheme, the 16.5% limited cost business test, and the 1% first-year reduction). |
| `check_coverage` | What is loaded, how current it is, and what is not covered. |

All tools are read-only.

## Try

> A director owes their company £30,000 at the year end. When is section 455 tax due, and how do they get it back?

## About

This repository holds the connector's public listing files. The server runs at https://tax-uk.acquill.com. It is published by [Acquill](https://acquill.com/uk-tax-connector), which makes an AI agent for accounting firms. Acquill also publishes free tax connectors for [Canada](https://acquill.com/canadian-tax-connector), [Australia](https://acquill.com/australian-tax-connector), [New Zealand](https://acquill.com/new-zealand-tax-connector) and [the United States](https://acquill.com/us-tax-connector).

It is a research tool, not tax advice. HM Revenue & Customs does not endorse it. Questions are answered and not stored. See the [privacy page](https://tax-uk.acquill.com/privacy).

Support: hello@acquill.com
