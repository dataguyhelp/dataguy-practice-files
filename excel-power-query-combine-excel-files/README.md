# Excel Power Query: Combine Excel Files | One Refresh

Practice files for the @dataguy_help video "Excel Power Query: Combine Excel Files | One Refresh". Video link: coming soon (added once the video is published).

All the data is made up (a small plant shop called Little Fern). Nothing here is real sales data.

## What's inside

- `sales_files/` has three monthly files, Sales_2026-01, 02 and 03. Each has a sheet named Sales with the columns Date, Region, Product, Units and Revenue. This is the folder you point Power Query at.
- `to_add_later/` has Sales_2026-04. Copy it into `sales_files`, then hit Refresh All to see the combined table grow without touching the query.
- `mistakes/` has two files that break things on purpose. Sales_2026-05_renamed_column has "Revenue" renamed to "Sales Amount". Staff_Rota is a stray file with no Sales sheet.

## How to follow along

1. Copy the whole folder somewhere short, like C:\PowerQuery, so the paths stay easy to read.
2. Combine only the three files in `sales_files` to start.
3. Use the other files when the video gets to them.

Tested in Microsoft 365 for Windows. Menu names can differ a little in other versions, and Get Data works differently on Mac and in Excel for the web, so check yours.
