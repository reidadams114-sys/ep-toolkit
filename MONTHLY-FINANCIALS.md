# Monthly Financials tab

The tab turns the month's Sage, CCB and tracker exports into the 10-slide board deck (.pptx) and the
one-page Finance Team Close Review (.docx). The calculations are a line-by-line port of the Python
reference from the Springs project and were checked against the November 2026 results.

## First-time setup

1. Sign in to the toolkit and open **Monthly Financials**.
2. **Load setup file:** the `monthly-financials-setup.json` that Claude prepared in the Springs project.
   It holds the account names, the carried-forward inputs and the October 2026 month record that
   November is measured against.
3. **Sage budget export:** load the 2026 budget export (`.xls` or `.xlsx`).
4. **Prior-year Dimension report** (optional): load it once a year.

After that, each month only needs the monthly files, a look at the inputs, **Generate**, the
downloads and **Save month record**.

## Where data lives

- **Monthly files** are read in the browser and held in memory only. They are never uploaded or
  saved, and they are cleared by "Clear monthly files" or by closing the page.
- **Saved to Supabase `toolkit_data`**, behind the same sign-in and row-level security as the rest of
  the toolkit (see `SECURITY-SETUP.md`):

  | Key | Contents |
  |---|---|
  | `mf_settings` | Rule settings (only the values that differ from the built-in defaults) |
  | `mf_inputs` | Inputs form, plus narrative and close-review edits by month |
  | `mf_names` | Account name to number map |
  | `mf_budget` | Parsed budget: account x location x month |
  | `mf_prior_year` | Prior-year Dimension totals: fund x location x account |
  | `mf_month_list`, `mf_month_YYYY-MM` | Month records; next month uses the prior month's record |

- No church financial data is stored in this repository. Account names, inputs and month records
  are loaded through the setup file, because the repository is public.

## Libraries

Loaded only when the tab is opened, pinned to exact versions with Subresource Integrity hashes:
SheetJS `xlsx@0.18.5`, `pptxgenjs@4.0.1` and `docx@9.18.0` from jsDelivr. If a library fails to load,
the tab says so and nothing else on the page is affected.

## Changing a rule

Rule settings (account ranges, location groups, CCB category names, pledge rate, review thresholds)
are JSON under **Settings (advanced)**. Claude in the Springs project sends updated settings, or a
code change when a rule can't be expressed in settings.
