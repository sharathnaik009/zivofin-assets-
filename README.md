# ZivoFin lender logo assets

This repository stores lender logos used to identify financial institutions in ZivoFin's product and lender comparison interfaces.

## Structure

- `lender-logos/`: lender SVG assets, one file per lender identity.
- `logo-index.csv`: workbook-name to asset mapping, including source and matching notes.
- `missing-logos.csv`: lenders that still need a verified logo source.

## Source and attribution

The initial SVG collection is sourced from the open Indian fintech asset dataset maintained by Finmarks:
https://github.com/Finmarks/Finmarks

Finmarks states that its repository's MIT licence applies to its code, schemas and metadata, **not to third-party logos**. Each logo remains the property/trademark of its respective owner. See:
https://github.com/Finmarks/Finmarks/blob/main/docs/trademarks.md

Assets are provided here for provider identification in factual comparison contexts. This repository does not grant a licence to use any brand mark, imply partnership, endorsement or certification, or replace the lender's brand guidelines. ZivoFin should verify the applicable brand usage terms before public deployment, especially for partnership or marketing placements.

Where a lender entry maps to a parent or group brand, the index marks it as an alias. Replace those with a lender-specific official asset when available.

## Formats

SVG files are kept in their supplied vector form. Do not recolour, distort or crop brand marks.
