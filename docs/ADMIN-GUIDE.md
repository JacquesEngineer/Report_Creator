# Administration Guide

## Create a customer

Open **Administration → Customers → New customer**. Enter company name, report title, footer and colours, then upload a logo. Select **Save customer**.

## Create a check sheet

Open **Administration → Templates → New template**. Add sections and checks. A check can require a photograph or comment. Save the template and select **Apply to inspection** to test it.

## Import Word

Open **Administration → Word import** and choose a `.docx` file. Headings are interpreted as sections. Paragraphs and table rows become checks. Review and correct the result in Template Builder.

## Publish to GitHub

Open **Administration → Publish → Download repository ZIP**. Extract it and copy the generated `assets`, `config`, and `templates` folders into the root of your GitHub project. Commit and push.

```bash
git checkout -b content/customer-name
git add assets config templates
git commit -m "Add customer and inspection template"
git push -u origin content/customer-name
```

Create and merge a pull request into `main`.
