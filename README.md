# Automatic calculation set up — admin UI prototype

Single-file, navigable HTML / CSS / JS prototype illustrating an admin flow for configuring how **progress volumes** (*Actuals* and *Orders in Progress*) are calculated, per **Country + Vendor** combination.

> Illustrative only — not a production build, not a final design. The styling approximates a BEES One-style web admin look (card-grouped form, radio cards, green on/off toggle, action bar, destructive confirm modal) and is intended for stakeholder walkthroughs.

## Live preview

Once GitHub Pages is enabled on this repo, the live URL will be:

```
https://<your-github-username>.github.io/auto-calc-admin-setup-prototype/
```

## Run locally

Clone the repo and open `index.html` in any modern browser. No build step, no server, no package manager:

```bash
git clone https://github.com/<your-github-username>/auto-calc-admin-setup-prototype.git
cd auto-calc-admin-setup-prototype
# Then double-click index.html, or open it from your browser's File menu.
```

DM Sans is loaded from Google Fonts at runtime — if you open it offline, the prototype falls back to your system sans-serif.

## Flow encoded

1. **List view** — table of existing *Country + Vendor* configurations with a summary pill per row (Actuals source + status count, Orders in Progress on/off + status count). Empty state when no configurations exist.
2. **Detail view** — *Country and Vendor* dependent selects, then two cards:
   - **Actuals**: Source picker (Orders / Invoices) using a radio-card pattern; statuses chip multi-select whose options change automatically with the source.
   - **Orders in Progress**: green enable / disable toggle. When enabled, Orders-only statuses chip multi-select. No Invoices option exists for this value.
3. **Source-switch confirmation modal** — fires when the admin tries to change Source while statuses are selected.
4. **Validation** — Save is blocked with inline errors when required fields are missing.
5. **Save success toast** — bottom-center dark toast with check icon.
6. **No-access state** — friendly empty state for users without admin scope.
7. **Edit existing configuration** — *Edit* button in the list view loads the detail in edit mode, prefilled.

## Status namespaces

The two status lists are baked in at the top of the `<script>` block in `index.html`:

| Source   | Statuses |
|----------|----------|
| Orders   | Pending, Placed, Confirmed, Modified, Available, In_transit, Delivered, Partial_delivery |
| Invoices | Open, Delivered, Paid, Overdue, Closed |

## Demo nav

A floating *Prototype demo flow* panel in the bottom-right corner lets you jump between key states without doing the full flow first:

1. List — empty
2. List — with rows
3. Detail — new (blank)
4. Detail — Orders selected
5. Detail — Orders in Progress on
6. Detail — validation error
7. Detail — Invoices source
8. Source-switch confirmation modal
9. Save success + list
0. No-access state

Click the `−` button on the panel to collapse it during a clean demo.

## What this prototype is **not**

- **Not pixel-perfect.** Tokens are illustrative — derived by eye, not from a design system export. The real BEES One design system is the source of truth.
- **Not the BEES One design system.** No real component library is imported; this is HTML approximating the look-and-feel.
- **Not a copy deck.** All copy (helper text, error text, toast strings) is placeholder English. A real copy review is required before any sign-off.
- **Sample data only.** Country, vendor and *Last updated by* values are illustrative; in production they'd come from the BEES One identity / scope API.
- **No backend.** Saved configurations persist only for the current browser session.

## Files

```
index.html    Single-file prototype
README.md     This file
```

## Iterating

- Add a new screen → copy a `<section class="view" id="view-...">` block in `index.html` and call `showView("view-...")` from a button.
- Change the country / vendor sample list → edit `VENDORS_BY_COUNTRY` and `COUNTRY_NAMES` near the top of the `<script>` block.
- Change the status namespaces → edit `ORDER_STATUSES` and `INVOICE_STATUSES` at the top of the `<script>` block; chips regenerate automatically.
- Swap the brand accent → change `--bees-yellow` in `:root`.

## License

No license declared. Code is provided as-is for illustration and stakeholder demos.
