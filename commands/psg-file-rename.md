# PSG Invoice File Rename

Read all PDF files in the current directory (`/Users/deanbedford/PLANet Systems Group Dropbox/(01) PLANet Systems Group/01 PLANet Management/PSG Invoices - Operation Invoice Received/00 Missing Invoices`) and rename them according to the PSG naming convention.

## Naming Convention
`YYYY MMDD <CompanyName> <Invoice#> <Amount-with-decimal-replaced-with-dash>.pdf`

Example: `2025 0927 SuperUltra VT3BWP2W-0001 10-27.pdf`

## Instructions
1. List all PDF files in the current directory (not subdirectories)
2. **Skip any files that already start with the pattern `YYYY MMDD`** (e.g., files starting with "2025 0927" or "2024 1106")
3. For each file that needs renaming:
   - Read the PDF to extract:
     - Date (invoice date or date of issue)
     - Company name (vendor/supplier name)
     - Invoice number
     - Total amount (use the final amount due)
   - Format the filename:
     - Date: YYYY MMDD (e.g., 2025 0927 for September 27, 2025)
     - Company: Use short, recognizable company name (no special characters except hyphens)
     - Invoice#: Exact invoice number from the document
     - Amount: Replace decimal point with dash (e.g., 10.27 becomes 10-27)
   - Rename the file using the `mv` command
4. After renaming, list all PDF files to confirm the changes

## Important Notes
- Only process PDF files
- Preserve the invoice number exactly as shown in the document
- For currency amounts, just use the numeric value without currency symbol
- If multiple currencies are present, use the primary/total amount
- Handle spaces in filenames carefully by using quotes in bash commands

## Vendor-Specific Rules

### PairDomains
For PairDomains invoices, include the domain name being renewed between the Invoice# and the Amount:
`YYYY MMDD PairDomains <Invoice#> <domain-name> <Amount> <Currency>.pdf`

Example: `2026 0106 PairDomains 1274601 entertaininginformation-com 25-64 USD.pdf`

Replace dots in domain names with hyphens (e.g., `example.com` becomes `example-com`).
