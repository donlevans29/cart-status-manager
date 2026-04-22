# Cart Status Manager — WordPress/WooCommerce Plugin
**Author:** Don Lamarr Evans | ASN Inc.
**Version:** 1.0.0
**Built:** April 2026
**Time to Build:** 12 hours (first WordPress plugin ever built)

---

## Project Overview

A WordPress/WooCommerce plugin that detects when a cart item's quantity changes and alerts the user after WooCommerce confirms the update server-side. Built as a technical assessment for a Technical Services Engineer position.

---

## Requirements

All four requirements were met:

### 1. Alert Behavior
- The alert must only trigger **after WooCommerce confirms** the quantity change
- It must **not trigger on page load or refresh**
- It must **not trigger when quantity is unchanged**
> Forces understanding of WooCommerce's cart update lifecycle.

### 2. SKU Edge Case
- If the product **has a SKU**, display: `"You just changed the quantity of SKU: [SKU] to [X]"`
- If the product **does not have a SKU**, display: `"You just changed the quantity of this product to [X]"`
> Tests defensive coding and real-world messiness.

### 3. Multiple Item Scenario
- If multiple cart items are updated at once, the alert must reference **only the item that changed most recently**
> Forces state tracking, not just DOM listening.

### 4. No Inline JS in Templates
- JavaScript must be **enqueued properly** via the plugin
- Candidate must explain why they chose that hook
> Tests knowledge of WordPress best practices.

---

## File Structure

```
cart-status-manager/
  cart-status-manager.php   ← PHP plugin file (WordPress/WooCommerce hooks)
  cart-detect.js            ← JavaScript file (browser-side logic)
```

---

## Problems Faced & How They Were Solved

### Problem 1 — Disk Space (ENOSPC Error)
**What happened:** Running `npm install` failed mid-stream with `ENOSPC: no space left on device`. Node modules are massive and the machine ran out of disk space during installation.

**How it was solved:** Freed 11GB of disk space then re-ran the install command. Also deleted the corrupted `node_modules` folder that was partially written during the failed install.

**Why:** npm installs hundreds of dependency files simultaneously. A failed install leaves corrupted partial files that must be manually removed before retrying.

---

### Problem 2 — Wrong Node Version (EBADENGINE Error)
**What happened:** Running Node v24 but WooCommerce packages require `^20.11.1`. The install threw engine mismatch warnings and failed.

**How it was solved:** Installed `nvm-windows` (Node Version Manager for Windows) to switch between Node versions. Switched to Node 20.11.1 which matched WooCommerce's required engine.

**Why:** WooCommerce's toolchain is pinned to specific Node versions. Running a newer version breaks compatibility with certain packages that haven't been updated yet.

---

### Problem 3 — PATH Not Updated After Install
**What happened:** After installing nvm-windows, the terminal still threw `'node.exe' is not recognized` even in a new terminal window.

**How it was solved:** Full system reboot. Windows PATH changes from installers don't always propagate to new terminal sessions without a reboot.

**Why:** Windows requires a full reboot for certain system-level PATH changes to take effect across all processes.

---

### Problem 4 — Scaffolded Plugin Crashed WordPress
**What happened:** The `npx @wordpress/create-block -t @woocommerce/create-woo-extension` command scaffolded a full block-based plugin structure that crashed the local WordPress installation.

**How it was solved:** Deleted the scaffolded plugin entirely and rebuilt from a single PHP file + one JavaScript file. This simpler architecture was more appropriate for the scope of the assignment.

**Why:** The WooCommerce extension scaffold is designed for complex block-based extensions. A cart quantity detector only needs a PHP hook to load a JS file — a single PHP file and a single JS file is the correct architecture for this problem.

---

### Problem 5 — Block Cart vs Classic Cart
**What happened:** The plugin was activated but the alert never fired. Inspecting the browser confirmed `cart-detect.js` was loading correctly. The issue was that the WordPress cart page was using the **WooCommerce Block Cart** (Gutenberg-based), not the classic cart.

**How it was solved:** Replaced the block cart with the classic WooCommerce cart shortcode:
```
<!-- wp:shortcode -->
[woocommerce_cart]
<!-- /wp:shortcode -->
```

**Why:** WooCommerce has two cart implementations. The Block Cart uses React and a completely different event system. It does not fire `updated_cart_totals` and does not use `input.qty` class selectors. The classic cart uses jQuery and fires the traditional WooCommerce JavaScript events that our plugin hooks into.

---

### Problem 6 — SKU Not in Cart DOM
**What happened:** Even with a SKU assigned to the product in WooCommerce, the alert was firing the fallback message ("You just changed the quantity of this product to X") instead of the SKU message. Inspecting the cart table DOM revealed that WooCommerce's classic cart does not output `data-sku` on the product name element by default.

**How it was solved:** Added a PHP filter hook `woocommerce_cart_item_name` to intercept the product name HTML output and inject a `<span>` with `data-sku` attribute before WooCommerce renders it to the page. This means the SKU data is already in the DOM when JavaScript needs it — no additional server request required.

**Why:** Rather than making an AJAX call from JavaScript to fetch the SKU after the page loads, injecting it via PHP at render time is faster, simpler, and more architecturally sound. The data travels with the HTML, not as a separate request.

---

### Problem 7 — Alert Firing When Quantity Unchanged
**What happened:** Changing quantity from 2 → 3 → back to 2, then clicking Update Cart was still triggering the alert. The requirement stated the alert must not fire if the quantity is unchanged.

**How it was solved:** Added a `focus` event listener that captures the original quantity value the moment a user clicks into the input field — before they change anything. The `change` listener then compares the new value against the original. If they match, `lastChangedItem` is reset to null and the function exits without alerting.

**Why:** The `change` event alone only tells you the value changed at some point — it doesn't tell you whether it returned to its original state. By capturing the baseline on `focus`, we have a true before/after comparison that satisfies the "unchanged quantity" requirement.

---

## Hooks Used & Why

### `wp_enqueue_scripts` (WordPress Action Hook)
**What it does:** WordPress's native event for managing script loading across the entire page.

**Why it was chosen:** It is the sanctioned WordPress way to load JavaScript. It handles dependency management (ensuring jQuery loads before our script), controls load order, enables cache busting via version numbers, and restricts loading to the cart page only via `is_cart()`. Never hardcode `<script>` tags in a WordPress plugin.

---

### `woocommerce_cart_item_name` (WooCommerce Filter Hook)
**What it does:** Intercepts the product name HTML output in the WooCommerce cart table before it is rendered to the page.

**Why it was chosen:** WooCommerce does not output SKU data in the classic cart table by default. This filter allowed us to wrap the product name in a `<span data-sku="...">` element so JavaScript could read the SKU directly from the DOM without making a separate AJAX request to the server.

---

### `updated_cart_totals` (WooCommerce JavaScript Event)
**What it does:** A WooCommerce custom JavaScript event that fires after the server has processed a cart update and refreshed the cart DOM via AJAX.

**Why it was chosen:** This is the critical architectural decision. Listening to this event instead of just the `input change` event ensures the alert only fires after WooCommerce confirms the update server-side. This satisfies the requirement that the alert must not trigger on page load or on input change alone — only after a confirmed server-side cart update.

---

## How the Browser Knows the Quantity Changed

Three events work together in sequence:

1. **`focus` on `input.qty`** — fires the moment a user clicks into a quantity input. Captures and stores the original value as a baseline using jQuery's `.data()` method.

2. **`change` on `input.qty`** — fires after the user modifies the value. Compares current value against the original captured on focus. If different, stores a reference to that input element in `lastChangedItem`. If the same, resets `lastChangedItem` to null.

3. **`updated_cart_totals`** — fires after WooCommerce processes the server-side cart update via AJAX. Checks `lastChangedItem` — if null, exits silently. If not null, reads the quantity, finds the SKU, builds the message, fires the alert, then resets `lastChangedItem` to null.

---

## What Would Break if WooCommerce Changed Its DOM Structure

**Breakpoint 1 — `input.qty` class:**
If WooCommerce renamed this class on quantity inputs, the `focus` and `change` listeners would stop detecting any user interaction. `lastChangedItem` would always remain null and no alert would ever fire regardless of what the user does.

**Breakpoint 2 — `.product-name [data-sku]` selector:**
If WooCommerce changed the cart table HTML structure, the DOM traversal using `.closest('tr').find('.product-name [data-sku]')` would fail silently. `sku` would return undefined and the fallback message would fire for every product regardless of whether it has a SKU assigned.

---

## How to Debug if the Alert Stopped Working

**Layer 1 — Confirm the JS file is loading:**
Open DevTools → Sources tab. Navigate to `plugins/cart-status-manager/cart-detect.js`. If it's missing, the `wp_enqueue_scripts` hook isn't firing — check that the plugin is active and `is_cart()` is returning true on the cart page.

**Layer 2 — Manually trigger the WooCommerce event:**
Open DevTools → Console tab. Run:
```javascript
jQuery(document).trigger('updated_cart_totals');
```
If the alert fires, the JavaScript logic is working correctly and the problem is WooCommerce not triggering the event — likely because the Block Cart is being used instead of the Classic Cart.

**Layer 3 — Check if lastChangedItem is holding a value:**
Add a temporary console.log inside the `updated_cart_totals` handler:
```javascript
console.log(lastChangedItem);
```
If it logs null after changing a quantity, the `change` listener isn't capturing the input — likely a class name change on the quantity input.

**Layer 4 — Inspect the DOM for data-sku:**
Right click the product name in the cart table → Inspect. Look for `<span data-sku="...">` wrapping the product name. If it's missing, the `woocommerce_cart_item_name` PHP filter isn't running — check that the plugin is active and the filter is registered correctly.

---

## Tools & Technologies Used

| Tool | Purpose |
|------|---------|
| WordPress | CMS platform and plugin architecture |
| WooCommerce | Ecommerce layer, cart hooks and events |
| PHP | Server-side plugin logic and filter hooks |
| JavaScript / jQuery | Client-side event detection and DOM manipulation |
| VS Code | Code editor with integrated terminal |
| Studio by WordPress (Local) | Local WordPress development environment |
| Git Bash | Unix-style terminal on Windows |
| Node.js v20.11.1 | JavaScript runtime for build tooling |
| nvm-windows | Node Version Manager for switching Node versions |
| Chrome DevTools | Debugging — Sources, Console, Elements inspection |

---

## Development Environment

- **OS:** Windows
- **Local Server:** Studio by WordPress (Local by WP Engine)
- **Node Version:** 20.11.1 (downgraded from v24 for WooCommerce compatibility)
- **WordPress Version:** Latest
- **WooCommerce Version:** 10.7.0
- **Cart Type:** Classic Cart (shortcode `[woocommerce_cart]`)

---

## Key Learnings

1. WooCommerce has two cart implementations — Block Cart and Classic Cart — with completely different event systems. Targeting the correct implementation is critical.
2. `wp_enqueue_scripts` is not optional — it is the sanctioned WordPress method for loading JavaScript and handles dependencies, load order, and scope management.
3. WordPress runs jQuery in no-conflict mode. The `jQuery(document).ready(function($) {...})` wrapper is required to safely use the `$` shorthand inside plugin JavaScript.
4. State tracking requires storing element references, not just values — you need the DOM anchor point to traverse to related elements like the SKU.
5. PHP filters are powerful tools for injecting data into the DOM at render time, eliminating the need for additional client-side AJAX requests.
6. The `focus` event is essential for true before/after comparison — `change` alone cannot tell you if a value returned to its original state.

---

*Built in 12 hours. First WordPress plugin. All requirements met.*
*"You don't do business to get money. You get money to do business." — Don Lamarr Evans*
