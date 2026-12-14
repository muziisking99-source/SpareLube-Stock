## Edit product descriptions

Add an Edit action to each product in Master Data. The edit form will load the selected product's current description, allow changes, and save them to the existing product record. Keep the item code, category, creation date, and stock history unchanged; refresh the product list after saving.

### Technical details
- Add a focused product-update mutation alongside the existing product hooks.
- Reuse the current dialog, input, and button patterns in the Products page.
