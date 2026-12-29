=== WocomPilot ===
Contributors: WocomPilot
Tags: woocommerce, one-page checkout, direct checkout, funnel, upsell
Requires at least: 6.0
Tested up to: 7.2
Requires PHP: 7.4
Stable tag: 8.4.0
License: GPL-2.0-or-later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

High-converting one-page WooCommerce instant checkout with unlimited offer funnels, upsells, single-product direct checkout, COD bot protection, and Elementor integration.

== Description ==

WocomPilot transforms WooCommerce into a fast, mobile-first direct checkout and offer funnel studio:

* **Unlimited Offer Funnels & Independent Landing Page Builder:** Create separate product offers with custom package badges, vertical or horizontal cards, custom product image sizes, an optional Independent Blank Canvas layout, per-funnel Before & After Checkout HTML/Scripts/Custom CSS IDE editors, and optional Elementor integration.
* **Optional Checkout Upsells:** Let shoppers add extra products between Billing Details and Order Summary with instant single-request cart & total updates.
* **Single Product Direct Checkout:** Turn every WooCommerce product page into an instant direct checkout page with rearrangeable billing fields, Size/Color selectors, and mobile-responsive Thank You pages.
* **COD Bot & Order Abuse Protection:** Built-in honeypot, minimum submission timer, per-IP and per-phone rate limiting, duplicate-order guard, blocklists, and `wcipc_verify_captcha` hook.
* **Complete JSON Funnel Export/Import:** Move entire funnels (products, images, Elementor landing page & Thank You page) across domains.
* **Meta Pixel Standard Events:** Zero-duplicate `ViewContent`, `InitiateCheckout`, `AddToCart`, `AddPaymentInfo`, and `Purchase` events with PixelYourSite, Facebook for WooCommerce, and WP Consent API compatibility.

== Installation ==

1. Upload `wocompilot.zip` via **Plugins -> Add New -> Upload Plugin**.
2. Activate WocomPilot (requires WooCommerce 7.0+ and PHP 7.4+).
3. Open **WocomPilot** in the WordPress admin sidebar to activate your license and create your first Offer Funnel.

== External Services ==

WocomPilot communicates with a configured license verification endpoint during manual admin license activation/checks and scheduled background WP-Cron checks (never during customer storefront page views). When verifying a license, the plugin transmits the license key, normalized site domain, and plugin/WordPress/WooCommerce/PHP version strings. When importing a funnel JSON file from another domain with image sideloading enabled, the plugin downloads the referenced product and page images from the source domain URLs listed inside that JSON file.

== Changelog ==

= 8.4.0 =
* Added Dizara Order Sync API / SafeCommerce CRM Key-Pair Synchronization: WocomPilot custom checkout fields and WooCommerce product variation attributes (Size, Color, and Color Note) now sync automatically to the exact WooCommerce order meta keys read by Dizara Order Sync API (`_billing__________________`, `_billing___________________`, and `_billing_______________________________________________________`) alongside `_wcipc_custom_fields_meta` so order dashboards and CRM sync match 100%.
* Added Per-Field CRM Key Mapping Selector & Quick-Add Presets: Added a `CRM Key` selector (`Auto-detect`, `Size`, `Color`, `Color Note`, `None`) on every Custom Field row in Offer Funnels and Single Product Direct Checkout, plus quick-add `+ Add Size Field`, `+ Add Color Field`, and `+ Add Color Note` buttons.
* Enhanced Variable Product & Wildcard Variation Attribute Sync: Forwarded and validated selected `attribute_*` variation choices (including wildcard "Any Size / Any Color" variations) in Single Product Direct Checkout (`frontend.js` + `WCIPC_Single_Product`), extracted variation Size/Color attributes cleanly into separate CRM keys on both Classic and Store API / Block checkouts, and reflected CRM `/order-sync` write-backs inside the WooCommerce Order Dashboard.
* Improved Incomplete Orders Capture: Updated `incomplete-orders-capture.js` and `WCIPC_Incomplete_Orders` to capture `wcipc_sp_cf_*` fields, `data-wcipc-crm-key` mappings, `color_note`, and Single Product variation changes cleanly.

= 8.3.3 =
* Fixed Shortcode Rendering in Header/Before & Footer/After Script Injectors: Added `WCIPC_Custom_Scripts::contains_shortcode()` and `WCIPC_Custom_Scripts::render_shortcodes_safely()` so WordPress `[shortcodes]` (such as sliders like `[swiftslide id="49"]`, template shortcodes, or galleries) pasted standalone or alongside HTML execute cleanly instead of printing as raw text or being miswrapped in `<script>` tags.
* Safe Conflict & Recursion Protections: Masked inline `<script>`, `<style>`, `<noscript>`, `<textarea>`, `<pre>`, and HTML comments before running `do_shortcode()`, guarded WocomPilot's own shortcodes (`[custom_product_checkout]`, `[wcipc_catalog_direct_checkout]`, `[wcipc_thankyou]`) against infinite recursion, memoized rendered sections per request to prevent duplicate slider execution across `<head>` and body hooks, and kept Global Header `<head>` safe from invalid visual HTML elements.

= 8.3.2 =
* Fixed Related Products, Upsells & Cross-Sells Order Button Layout in Single Product Blank Canvas Mode: Restricted the 2-column single-product canvas grid in `frontend.css` strictly to `.wcipc-sp-canvas-container > div.product:has(> .woocommerce-product-gallery):has(> .entry-summary)` instead of matching nested `ul.products li.product` cards, preventing Related Products `Order Now` buttons from shifting into a side column beside product thumbnails.
* Fixed Single Product Blank Canvas Wrapper Spacing & Add-to-Cart Exclusions: Scoped zero-margin canvas rules strictly to Offer landing pages so Single Product Direct Checkout keeps clean vertical breathing room, added `:not(.related *):not(.upsells *):not(.cross-sells *):not(ul.products *)` exclusions on `[name="add-to-cart"]` and `.summary .add_to_cart_button` hide rules, and added crisp top spacing for classic & Block Theme Catalog Direct Checkout buttons in `WCIPC_Catalog`.

= 8.3.1 =
* Fixed Single Product Gallery Over-Zoom / Stuck Zoom on Hover: Excluded `.zoomImg` from `.woocommerce-product-gallery` and `.wp-block-woocommerce-product-image-gallery` opacity/visibility overrides in `WCIPC_Single_Product`, `frontend.css`, and `frontend.js` `revealCanvasProductGallery()`, kept `.woocommerce-product-gallery__image` clipped (`overflow: hidden`) with unconstrained zoom dimensions (`max-width: none !important; max-height: none !important; pointer-events: none;`), and prevented premature double-initialization of `wc_product_gallery()` so hovering zooms cleanly and returns to default size when the pointer leaves.
* Added Calligraphic "W" Plugin Directory Thumbnail Icon: Added vector `assets/icon.svg` matching WocomPilot's calligraphic "W" mark and wired `PluginUpdateChecker` (`addResultFilter`) + `plugins_api` icon metadata in `wocompilot.php`.

= 8.3.0 =
* Fixed Direct Order Button (`#place_order`) Hidden on Product Pages: Scoped `.wp-block-add-to-cart-form`, `.wp-block-woocommerce-add-to-cart-with-options`, `.elementor-widget-woocommerce-product-add-to-cart`, JetWooBuilder, Divi, Bricks, Blocksy, WoodMart, Kadence, Flatsome, and `form.cart` Add-to-Cart hide rules strictly to Add-to-Cart forms/buttons with `:not(#place_order)` and explicit `#custom-direct-checkout-wrapper button#place_order` visibility guards across `WCIPC_Single_Product`, `WCIPC_Checkout_Customizer`, `frontend.css`, and `frontend.js`.
* Fixed & Restored Independent Blank Canvas Mode for Product Page Direct Checkout: Restored `#wcipc_sp_landing_canvas` with full Block/FSE Theme support (`WCIPC_Frontend::prepare_canvas_block_template_html()` stripping theme header, navbar, breadcrumbs, sidebar, and footer inside expanded patterns), Elementor Pro Single templates, and Classic WooCommerce `content-single-product` layout inside `.wcipc-sp-canvas-container` with zero-specificity `:where()` grid fallback, WooCommerce gallery script/style enqueues, and forced product media visibility so galleries never stay hidden at `opacity: 0`.
* Added Independent Blank Canvas Mode for Catalog & Category Page Customizer: Added `#wcipc_cat_landing_canvas` and `WCIPC_Catalog::is_canvas_mode_active()` supporting Block Themes (FSE), Elementor Archives, and Classic WooCommerce loops + Catalog Direct Checkout inside `.wcipc-cat-canvas-container`.
* Added Custom Header & Footer Script / CSS Injection for Product & Catalog Pages: Added Offer-Funnel-style IDE HTML/CSS/JS injection (`scripts_enabled`, `scripts_exclude_admins`, `<head>`/Before Checkout & `</body>`/After Checkout for Single Product; `<head>`/Before Catalog & `</body>`/After Catalog for Catalog & Category pages) via shared `WCIPC_Custom_Scripts::render_section_snippet()`.
* Collapsible Script Injector Editors (Collapsed by Default): Wrapped every Script / Custom CSS IDE editor across Offer Funnels, Product Checkout, Catalog & Shop, and Global Header & Footer inside `.wcipc-collapsible-card.is-collapsed` accordions showing live `Empty` / `Code Added · KB` badges and refreshing CodeMirror cleanly on expand.
* Fixed Duplicate Stray "Add Upsell Product" Button Under "(After Order Summary)": Removed the misplaced `#wcipc-add-upsell-row` footers under Custom Action Buttons in Offer Funnel Tab 6 and Product Checkout Card 5 so `Add Upsell Product` under **2. Upsells** works cleanly.

= 8.2.9 =
* Fixed Hide Default "Add to Cart" Button on Product Page Direct Checkout: Replaced `.product-type-simple` / `.single-product`-dependent selectors with high-specificity `<head>` inline CSS (`#wcipc-sp-hide-atc-css`), updated `frontend.css` rules covering classic WooCommerce, Elementor, WooCommerce Blocks (`wp-block-add-to-cart-form`, `wp-block-woocommerce-add-to-cart-with-options`), Divi, Bricks, and sticky Add-to-Cart bars, and added `frontend.js` inline-important DOM + `MutationObserver` enforcement while keeping variation dropdowns and swatches visible for variable products.
* Added Independent Blank Canvas Mode for Product Page Direct Checkout: Added `landing_canvas` (`#wcipc_sp_landing_canvas`) inside `Product Page Direct Checkout -> Activation & Product Page Display`, wired `WCIPC_Single_Product::is_canvas_mode_active()` into `WCIPC_Frontend::should_use_canvas_template()`, updated `templates/canvas.php` to render Elementor Pro Single templates or clean WooCommerce `content-single-product` layout inside `.wcipc-sp-canvas-container`, and added responsive canvas styles without theme header, navbar, page title, sidebar, or footer.

= 8.2.8 =
* Moved Checkout Form Max-Width & Custom ID to Panel 1: Moved `Checkout Form Max-Width (Per Funnel)` and `Custom Checkout Form ID (Optional)` into `Package Card Display & Styling` inside Tab `1. Products & Offer`.
* Fixed Custom Checkout Form ID Input Border & Prefix Layout: Replaced the unit overlay container with a dedicated bordered `.wcipc-prefix-input-group` so the text input frame, focus ring, and left `#` prefix badge render visibly and cleanly.

= 8.2.7 =
* Per-Funnel Checkout Form Max-Width Selector: Added an independent Checkout Form Max-Width control per offer (`680px`, `780px`, `960px`, `1140px`, `Full Width 100%`, or `Custom px` from `320px` to `2400px`) inside Tab `8. Scripts & Custom CSS` (`Independent Landing Page & Script Controls`), constraining only `.wcipc-checkout-form-anchor` while keeping Before/After landing sections full width.
* Optional Custom Checkout Form ID per Funnel: Replaced the pre-inserted static `#wocompilot_checkout` anchor with an editable per-funnel `#wcipc_checkout_form_id` field (blank by default unless set by the user), dynamically surfaced in IDE `#` / `href=` / `id=` code autocomplete and frontend wrapper output.

= 8.2.6 =
* Fixed Expand-Exit Code Editor Cut-Off: Anchored `.wcipc-ide-minimap-canvas` with absolute positioning inside `.wcipc-ide-minimap`, enforced normal `300px` body height cleanly, removed inline canvas pixel height locks, and synced `cm.setSize()` + `requestAnimationFrame` refresh so exiting fullscreen restores the full code view and status bar without clipping.
* Moved Add Upsell Product Button Below Table: Placed `#wcipc-add-upsell-row` inside `.wcipc-table-add-footer` below `#wcipc-upsell-items-table`, matching the main Offer Products layout.
* Order Button Alignment (Left / Center / Right): Added `#wcipc_btn_align_field` (`left`, `center`, `right`) under Order Button settings when `Full Width Button (100%)` is OFF, updating both the Live Checkout Preview and frontend WooCommerce checkout CSS cleanly across themes.
* Dedicated Checkout Form Jump ID (`#wocompilot_checkout`): Added unique `#wocompilot_checkout` anchor wrapper around the checkout form (with `scroll-margin-top: 24px`) so landing page CTA links can jump straight to checkout.

= 8.2.5 =
* Top-Left Expand / Exit Toolbar Layout: Replaced the decorative 3-dot traffic light icons in the top-left corner with the functional Expand / Exit fullscreen button and removed the duplicate right-side Expand button, giving right-side actions (`Clear` and `Save`) more breathing room.

= 8.2.4 =
* Find & Replace Panel: Added an inline Search & Replace bar (`Find` toolbar button or `Ctrl+F` / `Ctrl+H`) with match case (`Aa`), regular expressions (`.*`), match counter navigation (`Enter` / `Shift+Enter`), auto-unfolding of matches inside collapsed `<></>` blocks, single Replace, and atomic undoable Replace All.
* Top-Left Expand / Exit Fullscreen Icon: Added a dedicated Expand / Exit Fullscreen icon button directly in the top-left corner beside the IDE window controls, synced with the Expand button and `Esc` shortcut.
* Fixed Line-Arrow & Pill Collapsing Conflicts: Switched fold mark detection to avoid end-of-line `findMarks` boundary misses, isolated the fold gutter cleanly (`wcipc-foldgutter` with `foldGutter: false`), separated pill `mousedown`/`click` handling with `handleMouseEvents: false` so `<></>` clicks never conflict with cursor/selection or line arrows, and preserved active folded row highlights on Line 1.

= 8.2.3 =
* Right-Side Code Preview Minimap: Added an interactive syntax-colored minimap beside every IDE code editor showing document structure, collapsed block indicators, and a live viewport frame — click or drag anywhere in the minimap to jump and scroll smoothly.
* Dark / Light IDE Theme Switcher: Added a persistent Dark / Light theme toggle button directly in the code editor toolbar (`wcipc_ide_theme`), restyling the editor chrome, syntax palette, minimap, autocomplete dropdown, gutters, and fold pills cleanly for both modes.
* True Edge-to-Edge Fullscreen on Expand: Updated Expand mode to fill the full viewport (`inset: 0`) with body scroll lock and elevated modal/toast/hint z-index layering.
* Clickable Line Numbers & Fold Arrows: Both the gutter arrow (`▾` / `▸`) and the adjacent line number now highlight together on foldable lines and toggle block folding on click.

= 8.2.2 =
* IDE Code Folding for Every Block: Added clickable gutter toggles (`▾` / `▸`) and a toolbar `Fold` / `Unfold` button to collapse and expand `<></>` HTML tags, multi-line CSS/JS `{ }` blocks, and comments across all WocomPilot code editors.
* Auto-Collapse on Save & Highlighted Collapsed Pills: Top-level `<></>` blocks now auto-collapse when loading saved code or saving, with color-coded inline pills (`<section>`, `<style>`, `<script>`, `<div>`, `{ }`, comments) and left-accent row highlighting so folded blocks are easy to distinguish.
* Direct In-Editor Save Button: Added an orange `Save` button directly in the IDE toolbar (plus `Ctrl+S` / `Cmd+S`) supporting quick AJAX saves without page reload or leaving Expand/fullscreen mode.

= 8.2.1 =
* Improved (IDE Auto-Suggestions in Normal & Expand Modes): Fixed `.CodeMirror-hints` z-index layering (`100200`) behind Expand/Fullscreen mode (`100050`), raised modal backdrop layering (`100100`), fixed `Esc` key handling so closing suggestions does not prematurely exit Expand mode, ensured `code-editor` loads before `admin.js`, and added a unified context-aware HTML, CSS & JavaScript autocomplete engine covering tags, attributes, WocomPilot/WooCommerce selectors, CSS properties/values, DOM/jQuery/WooCommerce JS APIs, and bare CSS/JS blocks.
* Added (Code Editor Font Size Control): Added persistent `A-` / `13px` / `A+` font size adjustment buttons (`11px`–`24px`, saved in `localStorage`) inside the dark IDE toolbar across Global Header & Footer and Per-Offer Before & After Checkout editors.

= 8.2.0 =
* Feature (Independent Landing Page & Funnel Builder): Added **8. Scripts & Custom CSS** inside every individual Offer Funnel editor with full dark VS Code One Dark Pro IDE editors (`Wrap`, `Copy`, `Expand` fullscreen, modal `Clear`, live `Ln/Col` & KB meter, `+ <style>`, `+ <script>`, `+ <section>`, `+ <noscript>` quick-insert buttons).
* Feature (Per-Funnel Before & After Checkout Injection): Added independent **Before Checkout** (renders directly at the top of that offer's checkout form) and **After Checkout** (renders directly at the bottom of that offer's checkout form) fields supporting full HTML landing page sections, `<style>` CSS, `<script>` JavaScript, and automatic safe wrapping for bare CSS/JS.
* Feature (Independent Blank Canvas Mode): Added an **Independent Blank Canvas Mode** toggle per Offer Funnel (and selectable `WocomPilot Blank Canvas` WordPress page template via `templates/canvas.php`) to hide theme headers, navbars, titles, sidebars, and footers while preserving `wp_head()`, `wp_footer()`, WooCommerce checkout, Pixels, Fraud Shield, and Custom Scripts.
* Compatibility & Portability: Extended JSON Funnel Export/Import (`WCIPC_Exporter`) to package, sideload referenced media, remap URLs/shortcodes, and import `landing_canvas`, `scripts_enabled`, `before_checkout_code`, and `after_checkout_code` with full `unfiltered_html` security guards.

= 8.1.8 =
* Critical Fix: Eliminated infinite recursion between `WCIPC_Incomplete_Orders::create_table()` and `maybe_migrate_legacy_table()` when upgrading pre-existing `incomplete_orders` tables or running on older MySQL/strict `NO_ZERO_DATE` environments.
* Critical Fix: Added duplicate/legacy plugin collision guard in `wocompilot.php` so activating WocomPilot alongside an older copy shows an admin notice instead of triggering a fatal class redeclaration error.
* Critical Fix: Moved `plugin-update-checker` initialization onto `plugins_loaded` with PHP version, slug-conflict, `Parsedown::instance()`, and `\Throwable` guards so symlinked hosts or third-party plugin conflicts never crash login or `wp-admin`.
* Compatibility: Replaced PHP 7.3+ `array_key_first()` in `WCIPC_Pixel`, guarded `mb_strlen()` for hosts without `ext-mbstring`, and hardened `count()` in `WCIPC_Admin` for PHP 8+.

= 8.1.7 =
* Fix: Stopped WocomPilot checkout customization from injecting the store's base state/city/postcode (such as "Dhaka") into customer billing/shipping fields and orders when those fields are disabled or before a guest enters an address.

= 8.1.6 =
* UI Fix: Forced transparent background (`#00000000`) on `li#wp-admin-bar-wcipc-edit-offer-funnel` in `#wcipc-admin-bar-css` to prevent theme/plugin admin bar styles from overriding the "Edit Offer Funnel" item background.

= 8.1.5 =
* WordPress.org Compliance: Standardized plugin slug & text domain to `wocompilot` across all PHP files, created `/languages` directory, and updated `Tested up to: 7.2`.
* WordPress.org Compliance: Removed custom third-party plugin updater (`class-wcipc-updater.php`) so WordPress.org handles plugin updates natively.
* Coding Standards & Security: Added all missing `translators:` comments, ordered multi-placeholder strings, escaped all remaining output/exception values, replaced direct `unlink()`/`rename()` calls with `wp_delete_file()`/`WP_Filesystem::move()`, eliminated raw `<link rel="stylesheet">` echo in favor of `wp_enqueue_style()`, and hardened HPOS `$wpdb->prefix` table references.

= 8.1.4 =
* UX Enhancement: Automatically hides the Shipment selection row in Order Review whenever all available shipping options cost 0 (such as products with a 0-cost Free Shipping shipping class or free-shipping-only packages), while keeping WooCommerce's shipping inputs intact for clean order processing.
* Smart Mixed-Cart Detection: Automatically keeps or reveals the Shipment selection row immediately whenever the customer selects a paid-shipping product or combines free-shipping and paid-shipping products (e.g., via Upsells) so shipping charges remain selectable.

= 8.1.3 =
* UI Upgrade: Transformed Header & Footer Scripts / CSS injector fields into a full professional dark IDE code editor (VS Code One Dark Pro syntax palette, deep slate canvas, orange cursor & active-line highlight, full-height line-number gutter, custom dark scrollbars).
* UX: Added integrated dark IDE chrome bar with `+ <style>`, `+ <script>`, `+ <meta>`, `+ <noscript>` quick-insert pills, live `Wrap` toggle, 1-click `Copy`, `Expand` fullscreen mode (`Esc` to exit), modal-confirmed `Clear`, and a live VS Code-style status bar (`Ln/Col`, line count, KB meter).
* Fix: Fixed CodeMirror height/scrollbar clipping so the dark gutter and canvas fill the editor cleanly with zero blank gaps.

= 8.1.2 =
* UI Polish: Moved the Offer Funnels count badge from the top-level `WocomPilot` sidebar menu item onto the `Offer Funnels` submenu item with a matching orange pill badge.
* UI Polish: Promoted the `Edit Funnel` button out of the 3-dot row dropdown into a prominent, interactive inline button positioned right after the Shortcode copy box beside the 3-dot menu.

= 8.1.1 =
* UI Fix: Moved `License Active` and `Support` buttons into a sleek 3-dot topbar dropdown menu with live license status indicator dot so all 7 topbar menu tabs (including `Protection`) remain fully visible without overlapping or clipping.
* UX: Extended the `Unsaved Changes` warning modal, browser unload guard, and topbar `Unsaved` indicator pill across ALL WocomPilot panels (Offer Funnels, Product Checkout, Catalog & Shop, Incomplete Orders Settings, Pixel Setup, Header & Footer Scripts/CSS including CodeMirror, and Protection).
* Meta: Updated Plugin URI, Author URI, and Updater homepage/author links to `https://WocomPilot.netlify.app/`.

= 8.1.0 =
* Feature: Added Custom Header & Footer Script / CSS Injection Studio (`WocomPilot -> Header & Footer`) to inject custom `<script>`, `<style>`, `<link>`, `<meta>`, or bare CSS/JS directly into site `<head>` (`wp_head`) and footer (`wp_footer`).
* Security: Strictly restricted Header & Footer script editing to Administrators with `unfiltered_html` capability, added nonce validation, 100 KB per-field bounds, and automatic exclusion from `wp-admin`, AJAX, REST, Cron, and Elementor editor/preview.
* UX & Performance: Integrated conditional WordPress CodeMirror syntax highlighting, 1-click tag insertion helpers (`+ <style>`, `+ <script>`, `+ <meta>`, `+ <noscript>`), sitewide/checkout/funnel scope controls, and non-autoloaded option storage (`wcipc_custom_scripts_settings`).

= 8.0.1 =
* Security: Hardened client IP resolution against spoofed CF-Connecting-IP / X-Forwarded-For headers using Cloudflare CIDR & trusted-proxy verification.
* Security: Enforced anti-bot submit timer tokens on WocomPilot checkouts, guarded wildcard IP blocklists against `*` self-lockout, and restricted `wcipc_is_dev_site` filter to local/development environments.
* Security: Added per-IP rate limiting, same-host URL validation, and array caps to public Meta CAPI, TikTok EAPI, and Incomplete Orders AJAX endpoints; moved Meta CAPI access token out of URL query string into request body with explicit `sslverify => true`.
* Security: Neutralized CSV formula injection (DDE) in Incomplete Orders CSV export, hardened Elementor `<style>` placeholder sanitization against XSS, and switched variation price DOM updates to inert document parsing.
* Bugfix: Fixed malformed 6-argument `get_option()` call in `uninstall.php`, protected shared `incomplete_orders` table from unintended drop, fixed double-escaped Store API error entities, upgraded PHP 8+ Sodium catches to `\Throwable`, and cleaned orphaned page meta when reassigning offer/Thank You pages.
* Performance: Eliminated full-table phone scans & `SHOW TABLES`/`SHOW COLUMNS` queries on every `wp-admin` page load via cached indexed `COUNT(*)` and schema-version flags; added `session_token` DB index; stopped product/post saves from invalidating nav exclusion cache; bounded admin page queries; removed duplicate `calculate_totals()` on Catalog Buy Now redirects; chunked bulk DB deletes.

= 8.0.0 =
* Major Rebrand (**WocomPilot Pro**): Rebranded WocomPilot to **WocomPilot** with a bespoke calligraphic **"W"** Deep Orange SVG logo (`logo.svg` & `menu-icon.svg`), preserving 100% backward compatibility with all existing offers, Elementor pages, shortcodes, JSON imports, and domain licenses.
* Feature (**Pixel Setup — Complete Meta Pro + TikTok Pro**): Upgraded Meta Pixel panel to **Pixel Setup** (Global & Per-Funnel Tab 7) with complete **TikTok Pixel (`ttq.instance`) + TikTok Events API v1.3** alongside **Meta Pixel + Graph API v27.0 CAPI**, automatic 30-day `ttclid` & `_ttp` cookie capture, E.164 SHA-256 Advanced Matching, Catalog Content ID selector (Product ID vs SKU), granular per-event toggles, optional legacy `CompletePayment`, 1-click live Server Test Event buttons, and independent strict Funnel-First priority.
* Fix (**Incomplete Orders Unique Data Only + CRM Sync**): Enforced strict global phone deduplication across `{$wpdb->prefix}incomplete_orders` (never creating duplicate rows when the same phone/data already exists), added 1-click **Remove Duplicates** cleanup & live CRM Sync status indicator for `dizara-order-sync-api` (`/wp-json/dizara/v1/incomplete-orders`).
* Performance (**Blazing-Fast Product Switching & Checkout Placement**): Replaced 150-order PHP hydration in Fraud Shield cooldowns with single-query indexed direct SQL (HPOS + Legacy, `< 2ms`), added a lightweight `?wc-ajax=update_order_review` fast-path bootstrap, removed artificial frontend swap delay, suppressed intermediate cart recalculations during swaps, and memoized post-order incomplete cleanup to run strictly once.

= 7.17.0 =
* Fix (CRM Incomplete Orders Sync & Bullet-Proof Auto-Remove): Unified Incomplete Orders storage directly onto `{$wpdb->prefix}incomplete_orders` (matching Dizara Order Sync API / SafeCommerce CRM `GET /wp-json/dizara/v1/incomplete-orders`), added automatic one-time migration from `wcipc_incomplete_orders`, aligned `created_at` to UTC/GMT and refreshed `created_at` on partial lead updates so CRM polling captures every complete lead (name + phone + address), and hardened **Auto-Remove When Order Completes** with session-token + phone matching across all checkout hooks, XHR abort on Place Order, and a 10-minute post-order lock preventing late `sendBeacon` ghost rows.
* Feature (Global Meta Pixel & CAPI Studio + Strict Funnel-First Override): Added a dedicated **WocomPilot → Meta Pixel** panel (in both top menubar and sidebar submenu with a Meta Blue icon) for sitewide **Global Meta Pixel ID**, **Graph API v27.0 Conversion API Token**, and **Test Event Code**, strictly enforcing Funnel-Based Pixel priority so Global Pixel ONLY fires when a funnel's dedicated pixel is disabled or empty.

= 7.16.1 =
* Critical Pixel Engine Fix: Removed the `Object.defineProperty(window, 'fbq')` proxy that interrupted Meta's `fbevents.js` initialization before `.queue`/`.version`/`.loaded` were assigned, replacing it with a 100% non-invasive Performance Resource Timing (`facebook.com/tr/`) + `fbq.queue` + `pysOptions` + inline-script deduplicator.
* Full-Funnel Meta Pixel Standard Events Coverage: Completed end-to-end standard event firing (`PageView`, `ViewContent`, `AddToCart`, `InitiateCheckout`, `AddPaymentInfo`, `Purchase`) across **Offer Funnels**, **Single Product Page Checkout** (with live variation & quantity tracking), and **Catalog & Shop** (firing `AddToCart` on "Order Now" clicks + supporting both single-item and multi-item Direct Checkout carts), plus E.164 Bangladesh country-code phone hashing (`8801...`) + `country` + `external_id` for higher CAPI Event Match Quality (EMQ).

= 7.16.0 =
* Critical Fix (Zero Double Meta Pixel Events & Confirmed-Order-Only Purchase): Added an early `<head>` `fbq` observer (`window.__wcipcFbqSeen`), `fbevents.js` `getState()` pixel check, PixelYourSite static + dynamic event detection, `autoConfig = false` on dedicated funnel pixels (stopping Meta heuristic false `Purchase` events on button clicks), strict confirmed-order status allowlist (`processing`, `on-hold`, `completed`) for Purchase Browser & CAPI events, native `woocommerce_thankyou` single-fire tracking, persistent `localStorage` + `sessionStorage` Purchase deduplication, and validated-only `AddPaymentInfo` (never fires on incomplete/fake checkout attempts).
* Critical Fix (Catalog & Category Direct Checkout Blank Page): Fixed blank Checkout page after clicking "Order Now" on Shop/Category pages by replacing the one-shot `render_block` blank-return bug with clean `[wcipc_catalog_direct_checkout]` rendering at `the_content` priority 5 + Elementor & FSE support, explicitly flushing `WC()->cart->set_session()` and `WC()->session->save_data()` with `nocache_headers()`, and passing `wcipc_pid` for automatic self-healing cart restore if a cache/CDN drops guest cookies.

= 7.15.3 =
* Fix (Incomplete Orders Valid BD Phone Only): Enforced strict valid Bangladeshi mobile validation (`013`–`019`, exact 11 normalized digits, non-junk, non-blocklisted) on **both** frontend capture (`incomplete-orders-capture.js`) and server-side AJAX (`WCIPC_Incomplete_Orders::ajax_save_incomplete_order()`) by default, added a **Capture Valid BD Mobile Numbers Only** setting toggle, replaced deprecated `current_time('timestamp')` deduplication with `wp_timezone()`, and added a 1-click **Clean Invalid BD** button in the Incomplete Orders Recovery Studio to remove previously captured invalid rows.

= 7.15.2 =
* UI Enhancement (Sidebar Submenu & Colorful Icons): Mirrored all 5 top menubar views (**Offer Funnels**, **Product Checkout**, **Catalog & Shop**, **Incomplete Orders**, and **Protection**) inside the WordPress admin sidebar submenu with distinct colorful SVG icon badges, live pending badge on Incomplete Orders, accurate active submenu highlighting (`submenu_file`), and matching colorful icon accents in the top menubar.

= 7.15.1 =
* UI & Formatting Fix: Decoded WooCommerce local currency entities (`&#2547;&nbsp;` → clean `৳` matching store currency position & separators) across all Incomplete Orders KPI cards and cart totals, replaced the hardcoded `$` KPI icon with the store's local currency symbol, converted Lead Time & Blocked Log timestamps to exact local time (both WP timezone & browser local timezone), and redesigned the top navigation bar into a sleek single-line frosted SaaS header with zero wrapping.

= 7.15.0 =
* Feature (Bangladeshi Invalid Phone Pattern Shield): Enabled strict Bangladeshi mobile validation (`013`–`019` active BTRC prefixes, exact 11 digits) by default inside `WCIPC_Protection`, rejecting invalid characters, inactive prefixes (`010`, `011`, `012`), repeated-digit spam (`01777777777`, `01700000012`), alternating patterns (`01712121212`, `01701010101`), and sequential fakes (`12345678`, `87654321`) while auto-normalizing valid `+880` / `00880` / `10-digit` / Bangla (`০-৯`) numbers.
* Feature (Incomplete Orders Recovery Studio): Added dedicated `WCIPC_Incomplete_Orders` engine (`{$wpdb->prefix}wcipc_incomplete_orders` table, auto-capture debounce + phone blur + `sendBeacon` exit capture, automatic cleanup when order completes) and a full-featured **Incomplete Orders** dashboard with live KPI cards, status tabs, search/date filters, CSV & JSON export, capture settings drawer, BD operator badges, and 1-tap clickable **Direct Call (`tel:`)** & **WhatsApp Call/Chat (`wa.me`)** buttons.

= 7.14.0 =
* Major Security Upgrade (Bullet-Proof Fake & Duplicate Order Shield): Rebuilt `WCIPC_Protection` to protect **ALL** WooCommerce checkouts sitewide (Offer Funnels, Single Product, Catalog Direct, Standard Checkout, CartFlows, and WooCommerce Checkout Blocks / Store API), added explicit opt-in **Admin Testing Bypass** (OFF by default so testing works immediately), normalized Bangla/Arabic digits (`০-৯`) and last-10-digit phone numbers (`017...`, `+88017...`, `0088017...`, `17...`) with wildcard/CIDR blocklists, added signed HttpOnly **Browser Device Cookie Lock**, database-backed (`wc_get_orders`, HPOS-compatible) **Phone & IP Cooldowns**, junk/BD phone validators, customizable per-rule error messages, a **Recent Blocked Attempts Log**, and **1-Click Block Phone / Block IP** buttons inside every WooCommerce Order.

= 7.13.0 =
* Critical Fix: Resolved funnel preview and Edit with Elementor critical errors by fixing double-instantiation on `action=elementor`, skipping pixel runtime inside Elementor preview mode, wrapping pixel/CAPI runtime in `\Throwable` guards, and cleaning `empty(... ?? false)` expressions in `WCIPC_Offers`.
* UI Redesign: Sorted Offer Funnels newest-first, moved the 7-tab Offer Editor navigation into a sticky left-side vertical panel, added live `38x38px` product thumbnails beside each product selector, moved **+ Add Product Option** below the product list, and pinned a sticky Save bar across every editable panel.

= 7.12.0 =
* Feature (Per-Funnel Meta Pixel & CAPI): Added **7. Meta Pixel & CAPI** tab inside every Offer Funnel editor allowing optional individual **Meta Pixel ID**, **Token-Based Conversion API (Graph API v27.0)**, and **Test Event Code** per funnel. Fires isolated `fbq('trackSingle')` + deduplicated server-side CAPI events (`PageView`, `ViewContent`, `InitiateCheckout`, `AddToCart`, `AddPaymentInfo`, and `Purchase` with SHA-256 hashed customer PII for high EMQ), and automatically falls back to the sitewide default pixel when disabled or left blank.

= 7.11.0 =
* UI Fix (Funnel Import Modal): Constrained the Import Funnel modal to viewport height with an independently scrollable body, pinned action footer (`Cancel` & `Import Complete Funnel` always clickable), compact dropzone, and collapsible **Custom Funnel Name (Optional)** section.
* Feature (Catalog & Shop Grid Columns): Added device-based **Products Per Row** controls for **Desktop** (`2–6` or Theme Default) and **Mobile** (`1–3` or Theme Default) synced live with the **Live Catalog Card Preview** (Desktop & Mobile frame toggle + 6 live cards) and enforced across Classic, Elementor, and WooCommerce Block product grids.

= 7.10.3 =
* Fix (Chunked Funnel Import): Fixed "Import session expired" error on domains using `utf8`/`utf8mb3` MySQL tables (which silently rejected 4-byte emojis in `wp_options`) or hosting-level persistent object caches (`object-cache.php` / Redis / Memcached). Import jobs now stage in a `.htaccess`-protected temporary file inside `wp-content/uploads/wcipc-import-tmp/` with pure-ASCII base64 DB fallback, explicit write verification, and charset-aware `_elementor_data` encoding.

= 7.10.2 =
* Updated plugin landing page URL (`Plugin URI`, `Author URI`, and updater metadata) to `https://WocomPilot-xi.netlify.app/`.

= 7.10.1 =
* Critical Hotfix: Eliminated infinite recursion between `WCIPC_Single_Product::filter_is_checkout_on_product_page()` and `WCIPC_Catalog::is_direct_checkout_page()` (which called `is_checkout()` inside a `woocommerce_is_checkout` filter chain, causing 503 Service Unavailable / Critical Errors on frontend pages while wp-admin stayed unaffected).

= 7.10.0 =
* Enhancement: Unified **Catalog & Category Direct Checkout** with WocomPilot's **Single Product Direct Checkout** form and **WocomPilot Thank You Page**—clicking any Shop or Category Direct Checkout button now renders the exact same billing fields, Size/Color selectors, compact product & quantity stepper bar, Delivery Charge cards, Direct Order button, COD protection, Meta Pixel events, and WocomPilot Thank You page (fully compatible with both Classic Checkout and WooCommerce Checkout / Order Confirmation Blocks).

= 7.9.0 =
* Feature: Added **Catalog & Shop Customizer** (`WocomPilot → Catalog & Shop`) to convert Shop, Category, Tag, and Product Grid "Add to Cart" buttons into Direct Checkout buttons (Instant Buy Now to Checkout or Product Direct Checkout Form), customize Simple & Variable button text, colors, padding, radius, and width, style Product Title & Price desktop/mobile font sizes, weights, and colors, customize Sale badges, and polish product cards—with a live Desktop/Mobile 2-card preview and full WooCommerce Classic + Block theme compatibility.

= 7.8.3 =
* Hotfix: Fixed `Undefined constant "PHP_URL_EXTENSION"` typo (changed to `PATHINFO_EXTENSION`) inside `WCIPC_Exporter::remap_elementor_node()` during Elementor landing page finalization.

= 7.8.2 =
* Critical Fix (Cross-Domain Funnel Import): Rebuilt the funnel importer into a 4-stage Chunked AJAX pipeline with a live progress bar (2 images per batch, 5 products per batch, atomic page/offer finalization) and full `\Throwable` exception protection—completely eliminating shared-hosting PHP timeouts, memory exhaustion crashes, broken Elementor designs, and unlinked landing pages.

= 7.8.1 =
* Fix (Elementor Import Design): Eliminated stale Elementor Document/CSS compilation during `admin-post.php`, normalized empty Elementor `settings` objects (`{}`), added `JSON_INVALID_UTF8_SUBSTITUTE` on import save, exported `_elementor_controls_usage`, cleared `_elementor_element_cache` & `_elementor_page_assets`, and preserved safe `<style>` blocks inside Elementor HTML widgets.
* Fix (Landing Page Association & Checkout Styling): Paused `save_post` checkout indexing during page import, prevented `index_post_checkout_meta()` from overwriting `_wcipc_has_checkout` to `0` on linked offer pages, prioritized `_wcipc_linked_offer_id` inside `detect_instant_checkout_page()`, added a `frontend.css` render fallback guard, and switched admin page selectors to `get_posts()` while preserving linked pages.

= 7.8.0 =
* Fix (Export-Import): Added automatic discovery of associated Elementor landing pages and Thank You pages on export (even when linked only via shortcode or Elementor widget), plus complete Elementor Document API data, page templates (`elementor_canvas`), custom CSS, and safe theme layout meta.
* Fix (Export-Import): Raised JSON decode depth (`128`), image cap (`120` images / `100 MB`), fixed WebP/AVIF media validation on PHP 7.4/8.0+, added automatic per-page Elementor CSS regeneration, and added a "Publish Imported Landing & Thank You Pages" toggle in the Import modal so imported Elementor pages appear immediately.

= 7.7.0 =
* Security: Replaced legacy Google Sheet CSV licensing with hardcoded Cloudflare Worker HTTPS API + Ed25519 asymmetric public-key signature verification (zero secrets or private keys in plugin code; cannot be overridden via wp-config.php).
* Security: Re-bound all 7 cross-module SHA-256 seals to the hardcoded Cloudflare Worker URL and Ed25519 Public Key, and encrypted stored license keys at rest using `sodium_crypto_secretbox`.
* Feature: Added `WCIPC_Updater` for server-gated 1-click WordPress automatic updates delivered exclusively to verified active licenses.

= 7.6.0 =
* Rebrand: Officially rebranded plugin to **WocomPilot** across all admin screens, Elementor widgets, notices, and exports (backward-compatible with legacy JSON funnel imports and all existing shortcodes/settings).
* Branding: Replaced dashboard logo and WordPress sidebar menu icon with the new Deep Orange geometric **F** monogram icon.

= 7.5.2 =
* UI: Removed confusing Checkout Block Compatibility Note notice from the dashboard.
* UI: Collapsed row Edit, Export, Duplicate & Delete actions into a clean 3-dot dropdown menu with icons, added confirmation alert modal for Export, and made the Shortcode column compact to give Offer & Funnel Steps and Products & Badges more room.
* Fix: Automatically excluded WocomPilot offer landing pages and Thank You pages from default WordPress theme header navigation menus (Block Themes `core/page-list` & Classic Themes `wp_page_menu`) so themes never flood or break their header layout.

= 7.5.1 =
* Hotfix: Fixed PHP parse error in `WCIPC_Offers::index_post_checkout_meta()` regex escaping.

= 7.5.0 =
* Critical Fix: Resolved infinite recursion in `WCIPC_Thankyou::ensure_thankyou_style()`.
* Security: Enforced server-side product & upsell allowlists on Offer Funnels and Single Product Direct Checkout (S1).
* Security: Added session-bound cryptographic signatures (`wcipc_offer_sig` / `wcipc_sp_sig`) to prevent offer/product ID tampering (S2).
* Security: Completed server-side validation for all custom checkout field types, option allowlists, and character length caps (S3).
* Security: Added `WCIPC_Protection` COD bot protection module (honeypot, timer, IP/phone rate limit, duplicate guard, blocklists, CAPTCHA hook) (S4).
* Security: Removed dead unauthenticated AJAX endpoint `instant_swap_checkout_product` (S5).
* Security: Hardened funnel JSON importer with pre-write limits, 5 MB/image & 40 MB total download budgets, `wp_safe_remote_get` SSRF protection, `wp_kses_post` sanitization when lacking `unfiltered_html`, and draft-by-default page imports (S6).
* Security: Added `Referrer-Policy: strict-origin-when-cross-origin`, `noindex`/`nofollow`, `nocache_headers()`, and invalid order-key rate limiting on Thank You pages (S7).
* Security: Removed custom Plugin File Editor blocking in favor of WordPress standard `DISALLOW_FILE_EDIT` (S8).
* Licensing: Eliminated all outbound HTTP requests on frontend visitor traffic; added transient cron lock, exponential backoff, 7-day lease + 14-day grace, dev-domain whitelist, non-autoloaded option storage, masked key display, and optional HTTPS Ed25519 API support so outages never interrupt customer checkouts.
* Performance: Switched all plugin options to `autoload = false`, added object caching for offers, save-time `_wcipc_has_checkout` page indexing, context-aware SPL class autoloading, and single `wcipc_db_version` migration.
* Compatibility & Lifecycle: Added `uninstall.php` with opt-in data cleanup toggle, WooCommerce missing admin notice, scoped empty-cart checkout filters, Cart/Checkout Blocks compatibility declaration, WP Consent API support for Meta Pixel, and `load_plugin_textdomain()`.
