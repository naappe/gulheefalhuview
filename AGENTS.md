# GULHEEFALHU VIEW — Mandatory Document Design Policy

## Owner-controlled design lock
All AI agents, automated tools and contributors MUST follow this policy. The approved master document design is locked. Only an explicit instruction from the repository owner authorizing a specific design change permits modification. General requests to update, fix, add features, create documents or refactor do not authorize redesign. Do not modify or weaken this policy without explicit owner approval.

## Single master architecture
- index.html is the canonical business workspace. Legacy entry points must delegate to it, not maintain independent templates.
- Maintain one shared document renderer, shared stationery, shared style system and shared financial calculation engine. Do not duplicate templates or introduce alternative layouts for quotation, tax invoice, delivery note or receipt.
- Document types may vary only in their required data, labels and conditional sections within the shared structure.
- Preserve the approved header, logo, GST TIN 1047940GST501, contact details, document reference and dates, recipient/project blocks, item table, totals region, footer, official seal and authorized signature.
- Preserve the approved green-and-white theme, white recipient/project headings with dark green text and thin borders, and monochrome print option. No solid green bands behind recipient/project labels.
- Preserve A4 layout, spacing, typography, mobile fit and PDF/print consistency. Do not substitute or regenerate official branding or signatures.
- Delivery notes omit pricing and provide receiver acknowledgement. Tax invoices show applicable GST, subtotal, discount, taxable amount and grand total. Receipts show actual payment information. Never invent tax or payment data.

## Change control
- Document creation changes data only, never the master design.
- Functional fixes must preserve the approved appearance. If a fix requires a visual change, explain the exact proposed change and obtain explicit owner approval before implementing it.
- Before any authorized template change, create a backup branch or identify an existing verified rollback commit. Review the diff and test all document types in mobile, desktop, colour, monochrome and PDF output.
- Never delete existing records, assets or functionality as part of a design change without explicit approval.
- Report actual changes, test results, limitations and commit references. Do not claim tests were performed if they were not.
- If instructions conflict with this policy or authorization is unclear, stop the design change and ask the owner.
