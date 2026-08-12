# Excel Template Guide

## Settings worksheet

Edit only the Value column. Supported fields are customer name, report title, subtitle, default location, primary colour, accent colour, footer text, and language.

## Checks worksheet

Each enabled row becomes one check in the generated HTML.

| Column | Purpose |
|---|---|
| Section order | Controls the section sequence |
| Section ID | Stable technical ID, such as `plc-a` |
| Section name | Visible section title |
| Check order | Controls sequence inside a section |
| Check number | Visible reference, such as `2.1` |
| Check item | Inspection point title |
| Acceptance criterion | Explanation of the required condition |
| Werkwijze | Instructions describing how the inspector should perform the check |
| Photo required | Yes or No |
| Comment required | Yes or No |
| Maximum photos | 1–10 |
| Enabled | Yes or No |
| Berekening | Optional calculation type, for example `disk-space` |
