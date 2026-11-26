# EJS Exercise: Inventory Page

**Time:** about 90 minutes | **Total:** 20 points (+2 bonus)

You will add an **Inventory** page to the CSIS228 Store. It shows which products are running out and lets the user filter them.

By the end you should be able to:

- pass data from a controller to a view
- use conditions and loops in EJS
- write a partial and pass values to it
- keep a form's state after it is submitted
- explain the difference between `<%= %>` and `<%- %>`

## Before you start

1. Run `npm install`, then `npm run dev`.
2. Open <http://localhost:3000/products> and create at least four products with quantities **0**, **3**, **5** and **20**. Use real product names.
3. Read these files. Your code should follow the same pattern:
   - `src/route/product.view.route.js`
   - `src/controller/productViewController.js`
   - `src/views/products/index.ejs`

**Rules**

- Get your data from `productService.getAll()`. Do not change the service, repository, model or database.
- Keep calculations and filtering in the controller. Views only display data.
- Do not copy the HTML of the header or footer. Include the partials.

Every product has one of these statuses:

| Status | Quantity | Text to display |
|--------|----------|-----------------|
| `out`  | 0        | Out of stock    |
| `low`  | 1 to 5   | Low stock       |
| `ok`   | 6 or more | In stock       |

---

## Part 1: Create the page (5 points)

Create:

- `src/controller/inventoryViewController.js`
- `src/route/inventory.view.route.js`
- `src/views/inventory/index.ejs`

Then:

1. Make `GET /inventory` render your view, and register the router in `src/index.js`. Where must it go relative to `notFoundHandler`?
2. Show the products in a table with the columns **Name** and **Quantity**. Each name links to that product's page.
3. Set the page title to `Inventory`.
4. Add an **Inventory** link to the navigation bar. You should only need to edit one file.

**Check:** the page lists all your products, and the Inventory link appears on every page.

## Part 2: A partial with parameters (4 points)

1. Create `src/views/partials/stockBadge.ejs`. It receives a `status` and displays the matching text from the table above, inside a `<span>`. Give each status its own CSS class.
2. Have the controller add a `status` to each product it sends to the view.
3. Add a **Status** column to the inventory table that includes the partial once per product.
4. Add styles to `src/public/css/style.css` so the three badges look different.

Hint: the second argument of `include` is an object.

```ejs
<%- include('some/partial', { name: 'value' }) %>
```

**Check:** your products with 0, 3, 5 and 20 show Out of stock, Low stock, Low stock and In stock.

## Part 3: Summary (3 points)

Above the table, display:

- the number of products
- the total number of units in stock
- the number of products that are out of stock

Below these, show the warning **"Some products need restocking."** only if at least one product is `out` or `low`.

**Check:** with only the four products above, you see 4 products, 28 units, 1 out of stock, and the warning.

## Part 4: Filter (5 points)

1. Add a form to the page that sends a **GET** request to `/inventory`, with a `<select name="status">` offering All, Out of stock, Low stock and In stock. The value for All is an empty string.
2. In the controller, read `req.query.status` and filter the products shown in the table. The summary must still count **all** products.
3. After submitting, the chosen option must stay selected.
4. If the status is missing or is not one of `out`, `low`, `ok`, show all products.
5. If no product matches, show **"No products match this filter."** instead of the table.

**Check:**

| URL | Expected result |
|-----|-----------------|
| `/inventory` | all products, All selected |
| `/inventory?status=low` | the products with 3 and 5, Low stock selected |
| `/inventory?status=banana` | all products, All selected |

To test step 5, temporarily give the product with quantity 20 a quantity of 5, then filter by In stock.

## Part 5: Escaping (3 points)

1. Create a product with exactly this name, then open `/inventory`:

   ```html
   <img src=x onerror="alert('hello')">
   ```

2. In your inventory view, temporarily change the tag that prints the product name from `<%= %>` to `<%- %>`. Reload the page.
3. **Change it back**, and delete the product.

Answer in two or three sentences each:

- **a.** What was different between the two versions, and why? Use View Page Source to support your answer.
- **b.** What could an attacker do on a site that prints user input with `<%- %>`?
- **c.** If `<%- %>` is dangerous, why do we use it with `include`?

## Bonus (+2 points)

Highlight the navigation link of the section the user is in. For example, Products is highlighted on both `/products` and `/products/1`.

Do this **without** adding a variable to every `res.render` call. Look up `res.locals` in the Express documentation. The error page (try `/nothing-here`) must still work.

---

## What to submit

- your source code, without `node_modules` or `.env`
- screenshots of `/inventory` and `/inventory?status=low`
- your answers to Part 5
