# Changelog

## [8.4.0] - 2026-12-29
### Added
- **Dizara Order Sync API / SafeCommerce CRM Key-Pair Synchronization (`WCIPC_Checkout_Customizer`):**
  - Added automatic and explicit mapping from WocomPilot custom checkout fields and WooCommerce product variation attributes to the canonical CRM order meta keys (`_billing__________________` for `size`, `_billing___________________` for `color`, and `_billing_______________________________________________________` for `color_note`) on `woocommerce_checkout_create_order` and `woocommerce_store_api_checkout_order_processed`.
  - Added a `CRM Key` mapping dropdown (`Auto-detect`, `Size`, `Color`, `Color Note`, `None`) to Custom Checkout Fields across Offer Funnels and Single Product Direct Checkout (`WCIPC_Admin`, `assets/js/admin.js`), defaulting to `Auto-detect` so all existing funnels and product checkouts sync immediately with zero reconfiguration.
  - Added quick-add `+ Add Size Field`, `+ Add Color Field`, and `+ Add Color Note` buttons to Offer Funnel Custom Checkout Fields and `+ Add Color Note` to Single Product Direct Checkout.
- **CRM Write-Back Order Dashboard Sync (`WCIPC_Checkout_Customizer::display_custom_fields_in_admin()`):**
  - Updated the WooCommerce Order Dashboard `Additional Checkout Details` block to reflect live `_billing__________________`, `_billing___________________`, and `_billing_______________________________________________________` values when an order has been updated by the CRM via `/dizara/v1/order-sync` (`_dizara_synced_at`).

### Fixed & Improved
- **Variable Product & Wildcard ("Any...") Variation Attribute Sync (`WCIPC_Single_Product`, `assets/js/frontend.js`):**
  - Captured selected `attribute_*` values from `form.variations_form` into `#wcipc_sp_variation_attrs` (including initial pre-selected variations and `found_variation` / `reset_data`), validated them against the parent product's allowed variation options, and synced them into `WC()->cart->add_to_cart()` so wildcard variations preserve exact Size/Color attributes in WooCommerce orders and CRM payloads.
  - Separated variable product Size and Color line-item attributes cleanly into `_billing__________________` (`size`) and `_billing___________________` (`color`) instead of leaving `color` blank or losing both when `color_note` is present.
- **Incomplete Orders Capture Alignment (`WCIPC_Incomplete_Orders`, `assets/js/incomplete-orders-capture.js`):**
  - Extended capture selectors to include `#custom-direct-checkout-wrapper [name^="wcipc_sp_cf_"]`, honored `data-wcipc-crm-key`, added `billing_color_note` support (`#billing_______________________________________________________` and custom note fields), and triggered capture scheduling on `found_variation` and quantity stepper changes.

## [8.3.3] - 2026-12-28
### Fixed
- **WordPress Shortcode Support in Before/After Checkout & Header/Footer Injectors:**
  - Added `WCIPC_Custom_Scripts::contains_shortcode()` so standalone WordPress shortcodes (e.g., slider shortcodes like `[swiftslide id="49"]`) and mixed HTML + shortcode snippets are never misclassified as bare JavaScript and wrapped in `<script>` tags by `prepare_output()`.
  - Added `WCIPC_Custom_Scripts::render_shortcodes_safely()` using `do_shortcode()` while masking `<script>`, `<style>`, `<noscript>`, `<textarea>`, `<pre>`, and HTML comments with `strtr()`, temporarily neutralizing WocomPilot's own shortcodes (`custom_product_checkout`, `wcipc_catalog_direct_checkout`, `wcipc_thankyou`) via `try/finally` with a re-entrancy depth guard, and memoizing rendered section snippets per request so shortcodes never run twice across `wp_head` and checkout/catalog body hooks.

## [8.3.2] - 2026-12-28
### Fixed
- **Related Products, Upsells & Cross-Sells Order Button Layout in Blank Canvas Mode:**
  - Scoped `.wcipc-sp-canvas-container` 2-column desktop / 1-column mobile layout rules in `assets/css/frontend.css` strictly to `> div.product:has(> .woocommerce-product-gallery):has(> .entry-summary)` and added a `ul.products li.product { display: block; }` guard so loop product cards inside Related Products, Upsells, and Cross-Sells never split into 2-column grids with misplaced Order buttons.
- **Canvas Checkout Spacing & Loop Button Protections:**
  - Scoped the zero-margin canvas `#custom-direct-checkout-wrapper` reset strictly to offer landing pages (`:not(.wcipc-sp-canvas-page):not(.wcipc-cat-canvas-page)`) so Single Product Blank Canvas retains clean `22px 0 28px 0` vertical spacing.
  - Added `:not(.related *):not(.upsells *):not(.cross-sells *):not(ul.products *)` guards to `[name="add-to-cart"]` and `.summary .add_to_cart_button` hide selectors in `WCIPC_Single_Product` and `assets/css/frontend.css`.

### Improved
- **Catalog & Related Product Card Button Spacing:**
  - Added clean `10px` top margin and full/auto block-button wrapper alignment in `WCIPC_Catalog::print_catalog_inline_css()` across classic WooCommerce grids and Block Theme `wcipc-block-direct-wrap` buttons.

## [8.3.1] - 2026-12-28
### Fixed
- **Single Product Media Over-Zoom & Stuck Hover Zoom:**
  - Excluded `img.zoomImg` from `.woocommerce-product-gallery`, `.wp-block-woocommerce-product-image-gallery`, and `.wp-block-woocommerce-product-gallery` opacity/visibility overrides in `WCIPC_Single_Product::print_hide_add_to_cart_css()`, `assets/css/frontend.css`, and `assets/js/frontend.js` `revealCanvasProductGallery()`.
  - Enforced `.woocommerce-product-gallery__image { position: relative; overflow: hidden; }` clipping and `img.zoomImg` bounds (`max-width: none !important; max-height: none !important; pointer-events: none;`) without forcing `display: block` / `max-width: 100%` onto zoom layers.
  - Updated `revealCanvasProductGallery()` to defer fallback `wc_product_gallery(wc_single_product_params)` initialization cleanly until after `window.load` and only when WooCommerce has not already bound `.data('product_gallery')` or `.zoomImg`, eliminating duplicate zoom bindings and ensuring the product image resets to default size on mouse leave.

### Added
- **Calligraphic "W" Plugin Directory Thumbnail Icon:**
  - Added WocomPilot's calligraphic "W" vector icon at `assets/icon.svg` for `PluginUpdateChecker::setIconsFromLocalAssets()`, and wired `addResultFilter` + `plugins_api` (`plugin_information`) icon metadata in `wocompilot.php` so the thumbnail appears cleanly in WordPress Updates, Plugins details modals, and plugin directory feeds.

## [8.3.0] - 2026-12-28
### Fixed
- **Direct Order Button (`#place_order`) Visibility & Cross-Theme Add-to-Cart Hiding:**
  - Scoped `.wp-block-add-to-cart-form`, `.wp-block-woocommerce-add-to-cart-with-options`, `.elementor-widget-woocommerce-product-add-to-cart`, JetWooBuilder, Divi, Bricks, Blocksy, WoodMart, Kadence, Flatsome, and `form.cart` hide selectors strictly to Add-to-Cart forms/buttons with `:not(#place_order)` and `:not(.woocommerce-checkout)` across `WCIPC_Single_Product::print_hide_add_to_cart_css()`, `assets/css/frontend.css`, and `assets/js/frontend.js`.
  - Added explicit `#custom-direct-checkout-wrapper` / `#place_order` visibility protection in `WCIPC_Checkout_Customizer::build_button_inline_css()`, frontend CSS, JS cleanup, and checkout box fallback styles.
- **Product Media Visibility in Independent Blank Canvas Mode:**
  - Restored and hardened Product Page `Independent Blank Canvas Mode` (`#wcipc_sp_landing_canvas`) across Block/FSE themes (`WCIPC_Frontend::prepare_canvas_block_template_html()` with header/footer/navbar/breadcrumb/sidebar pattern filtering), Elementor Pro Single templates, and Classic WooCommerce `content-single-product` inside `templates/canvas.php`.
  - Enqueued WooCommerce single-product gallery scripts & styles (`wc-single-product`, `flexslider`, `zoom`, `photoswipe*`, `woocommerce-general`, `woocommerce-layout`) on product canvas pages and added CSS + `frontend.js` `revealCanvasProductGallery()` safeguards so `.woocommerce-product-gallery` never remains stuck at `opacity: 0`.
  - Applied zero-specificity `:where()` 2-column/mobile layout rules on `.wcipc-sp-canvas-container` so modern themes keep their own product styling while starter/classic themes receive a clean responsive grid.
- **Duplicate Stray "Add Upsell Product" Button Under "(After Order Summary)":**
  - Removed the two misplaced `#wcipc-add-upsell-row` footers under `Custom Action Buttons (After Order Summary)` in Offer Funnel Tab 6 and Product Checkout Card 5, eliminating the duplicate `#wcipc-add-upsell-row` ID conflict so **Add Upsell Product** under **2. Upsells** works cleanly.

### Added
- **Independent Blank Canvas Mode for Catalog & Category Page Customizer:**
  - Added `landing_canvas` (`#wcipc_cat_landing_canvas`) in `WCIPC_Catalog` and `Catalog & Category Page Customizer` admin UI, integrated `WCIPC_Catalog::is_canvas_mode_active()` into `WCIPC_Frontend::should_use_canvas_template()`, and added Block Theme (FSE), Elementor Archive, and Classic WooCommerce loop + Catalog Direct Checkout canvas rendering in `templates/canvas.php` and `assets/css/frontend.css`.
- **Custom Header & Footer Script / CSS Injection for Single Product & Catalog Pages:**
  - Extracted shared `WCIPC_Custom_Scripts::render_section_snippet()` & `WCIPC_Custom_Scripts::has_visual_html()`, adding Offer-Funnel-style IDE script/CSS editors (`scripts_enabled`, `scripts_exclude_admins`, `<head>`/Before & `</body>`/After code) directly inside `Product Page Direct Checkout` and `Catalog & Shop`.
- **Collapsible Script Injector Cards (Collapsed by Default):**
  - Added `WCIPC_Admin::render_collapsible_script_card()` wrapping every Script / CSS IDE editor across Offer Funnels, Product Checkout, Catalog & Shop, and Global Header & Footer in a clean collapsible panel collapsed by default with live `Empty` / `Code Added · KB` status pills and automatic CodeMirror refresh + auto-collapse upon expansion.

## [8.2.9] - 2026-12-28
### Fixed
- **Forced "Hide Default Add to Cart Button" Enforcement (`Product Page Direct Checkout`):**
  - Removed the `.single-product` and `.product-type-simple` ancestor dependencies that caused hiding to fail on Elementor Pro Single Product templates, WooCommerce Block templates (`wp-block-add-to-cart-form`, `wp-block-woocommerce-add-to-cart-with-options`), Divi, Bricks, and custom themes.
  - Added early high-specificity `<style id="wcipc-sp-hide-atc-css">` output in `wp_head` (priority `999`) via `WCIPC_Single_Product::print_hide_add_to_cart_css()` plus updated `assets/css/frontend.css` rules covering classic, builder, block, and sticky Add-to-Cart bars while preserving variation dropdowns, swatches, and `.woocommerce-variation` details on variable products and excluding `#custom-direct-checkout-wrapper` and related/upsell product loops.
  - Added `data-hide-atc="1"` and `forceHideDefaultAddToCart()` + `MutationObserver` + variation event hooks (`found_variation`, `show_variation`, `hide_variation`, `reset_data`, `wc_variation_form`, `updated_checkout`) in `assets/js/frontend.js` so dynamic theme scripts can never unhide the default Add to Cart button.

### Added
- **Independent Blank Canvas Mode for Product Page Direct Checkout:**
  - Added `landing_canvas` option (`#wcipc_sp_landing_canvas`) in `WCIPC_Single_Product` and a full-width **Independent Blank Canvas Mode** toggle tile in `Product Page Direct Checkout -> Activation & Product Page Display`.
  - Updated `WCIPC_Frontend::should_use_canvas_template()` (priority `999`) and `templates/canvas.php` so active single product pages hide the theme's header, navbar, page title, sidebar, and footer while cleanly rendering Elementor Pro single product templates or WooCommerce `content-single-product` inside a responsive `.wcipc-sp-canvas-container` (preserving `wp_head()`, `wp_footer()`, Meta/TikTok Pixels, Incomplete Orders, Fraud Shield, and Custom Scripts).

## [8.2.8] - 2026-12-28
### Changed & Fixed
- **Moved Funnel Max-Width & Custom ID to `1. Products & Offer`:** Placed `Checkout Form Max-Width (Per Funnel)` and `Custom Checkout Form ID (Optional)` inside `Package Card Display & Styling` (Card 1B) for quicker access alongside layout and accent styling.
- **Fixed Custom Checkout Form ID Field Appearance:** Styled `#wcipc_checkout_form_id` with a dedicated `.wcipc-prefix-input-group` container and left `.wcipc-prefix-badge` (`#`) so the input box border and focus highlight remain clearly visible.

## [8.2.7] - 2026-12-28
### Added
- **Per-Funnel Checkout Form Max-Width Selector:** Added independent `checkout_max_width` storage, sanitization (`WCIPC_Offers::sanitize_checkout_max_width()`), preset selector (`680px`, `780px`, `960px`, `1140px`, `full`, or `custom` `320–2400px`), and frontend `.wcipc-checkout-form-anchor` width scoping so each funnel controls its checkout width independently without shrinking full-bleed Before/After landing sections.
- **Optional Custom Checkout Form ID Field (`#wcipc_checkout_form_id`):** Replaced the hardcoded pre-inserted `#wocompilot_checkout` ID with an optional per-funnel custom ID field (`WCIPC_Offers::sanitize_checkout_form_id()`), omitted from the DOM when blank, and automatically suggested in IDE CSS `#`, HTML `id=`, and `href="#..."` autocomplete when filled in.

## [8.2.6] - 2026-12-28
### Added
- **Order Button Alignment (`Left` / `Center` / `Right`):** Added a 3-way `button_align` selector in Order Button settings whenever `Full Width Button (100%)` is disabled, with instant Live Checkout Preview updates and theme-agnostic frontend alignment rules in `WCIPC_Checkout_Customizer::build_button_inline_css()`.
- **Dedicated Checkout Anchor (`#wocompilot_checkout`):** Wrapped the rendered checkout form with a unique `#wocompilot_checkout` container (and native checkout fallback anchor + `scroll-margin-top: 24px`) plus IDE HTML/href autocomplete suggestions so landing page CTAs can jump directly to checkout.

### Changed & Fixed
- **Expand-Exit Viewport Cut-Off Fix:** Positioned `.wcipc-ide-minimap-canvas` absolutely inside `.wcipc-ide-minimap`, locked normal non-fullscreen IDE height cleanly to `300px`, cleared stale inline canvas dimensions on fullscreen toggle, and invoked `cm.setSize()` + `requestAnimationFrame` refresh on `Expand` / `Exit`.
- **Add Upsell Product Placement:** Moved the `Add Upsell Product` button (`#wcipc-add-upsell-row`) below `#wcipc-upsell-items-table` inside `.wcipc-table-add-footer` to match the Offer Products table footer.

## [8.2.5] - 2026-12-28
### Changed
- **Top-Left Expand / Exit Fullscreen Button:** Replaced the 3 decorative header dots in `.wcipc-ide-title-group` with the single functional `Expand` / `Exit` button and removed the redundant right-side Expand button so `Clear`, `Save`, and all IDE controls stay comfortably visible on one row.

## [8.2.4] - 2026-12-28
### Added
- **Search & Replace in IDE Editors:** Added an inline Find & Replace bar (`Find` button or `Ctrl+F` / `Cmd+F` / `Ctrl+H`) featuring Match Case (`Aa`), Regular Expressions (`.*`), live match count and navigation (`Enter` / `Shift+Enter`), automatic expansion of collapsed `<></>` blocks containing active matches, Replace, and single-undo Replace All.
- **Top-Left Expand / Exit Icon Button:** Added an Expand / Exit Fullscreen icon right beside the top-left IDE dots in the header, synced with fullscreen state and keyboard exit (`Esc`).

### Fixed
- **Line-Arrow Toggle & `<></>` Pill Click Conflicts:**
  - Fixed `findFoldMarksOnLine()` missing fold marks whose opening `<tag>` ended at line end, which previously left folded lines displaying downward `▾` arrows and caused duplicate marks when clicking gutter arrows.
  - Switched from built-in `'CodeMirror-foldgutter'` to dedicated `'wcipc-foldgutter'` (`foldGutter: false`) so WordPress's native CodeMirror fold addon cannot race or interfere with clicks.
  - Disabled `handleMouseEvents` on collapsed pill widgets and split `mousedown` suppression from `click` unfold so clicking a `<></>` pill never triggers stray cursor/selection jumps.
  - Preserved `.wcipc-folded-line` color tint and left accent bar on Line 1 even when `.CodeMirror-activeline` is active.

## [8.2.3] - 2026-12-28
### Added
- **Right-Side Code Preview Minimap:** Added a live syntax-colored `<canvas>` code overview minimap on the right side of every IDE editor with click and drag viewport scrolling, scaled document preview, and color-coded markers for collapsed `<></>` and `{ }` blocks.
- **Dark / Light Code Editor Theme Switcher:** Added a toolbar theme toggle button (`Light` / `Dark`, persisted in `localStorage`) that switches the editor frame, syntax highlighting tokens, minimap palette, autocomplete suggestions popup, gutters, fold pills, and status bar between VS Code One Dark Pro and Clean Studio Light+.
- **True Fullscreen Expand Mode & Layering:** Updated `.wcipc-ide-window.is-fullscreen` to fill the full viewport edge-to-edge (`inset: 0`) with body scroll lock and elevated toast (`100150`), modal (`100160`), and hint (`100200`) stacking order.
- **Line Number + Fold Arrow Collapsing:** Clicking either a foldable line number (`CodeMirror-linenumbers`) or its fold arrow (`CodeMirror-foldgutter`) now collapses or expands the `<></>` or `{ }` block, with matching hover cues on foldable gutter rows.

## [8.2.2] - 2026-12-28
### Added
- **IDE Code Folding (`<></>` & `{ }` Blocks):** Added clickable gutter toggles (`▾` / `▸`) and a toolbar `Fold` / `Unfold` button for collapsing and expanding `<section>`, `<style>`, `<script>`, `<div>`, multi-line `{ ... }` CSS/JS rules, and comment blocks (`<!-- -->`, `/* */`).
- **Auto-Collapse with Save & Color-Highlighted Block Pills:** Top-level `<></>` blocks automatically collapse on Save and when opening saved code, displaying color-coded pills (`--section`, `--html`, `--css`, `--js`, `--brace`, `--comment`), hidden line counts, and matching left-border row highlights.
- **In-Editor Save Button & Shortcut (`Ctrl+S` / `Cmd+S`):** Added a `Save` button directly in each code editor's top toolbar that saves changes inline via WordPress form POST (`fetch`) without reloading or closing Expand/fullscreen mode, while auto-collapsing saved blocks.

## [8.2.1] - 2026-12-28
### Improved
- **Context-Aware HTML, CSS & JavaScript Auto-Suggestions (Normal & Expand Fullscreen Modes):**
  - Fixed `.CodeMirror-hints` layering (`z-index: 100200`) so autocomplete popups render crisply on top of the expanded fullscreen IDE window (`z-index: 100050`) and styled `.CodeMirror-hints` with a matching VS Code One Dark Pro dark theme and language badges (`HTML`, `ATTR`, `CSS`, `VAL`, `JS`, `DOM`, `WC`).
  - Fixed `Esc` priority when expanded so pressing `Esc` closes an open autocomplete menu first without exiting fullscreen mode, raised `.wcipc-modal-backdrop` (`z-index: 100100`) for Clear confirmation inside fullscreen, fixed `.wcipc-ide-body` flexbox sizing in fullscreen, and guaranteed `code-editor` loads as a script dependency before `admin.js`.
  - Added a unified context-aware autocomplete engine (`smartCodeHint` + `inputRead` + `Ctrl+Space` / `Cmd+Space` / `Alt+/`) supporting HTML tags/attributes/values, CSS properties/values/at-rules/WocomPilot selectors (both inside `<style>` and bare CSS), and JavaScript/DOM/jQuery/WooCommerce checkout hooks (both inside `<script>` and bare JS).
- **Code Editor Font Size Adjustment Buttons:**
  - Added `A-` / `13px` / `A+` font size controls (`11px`–`24px`, click size pill to reset to `13px`, persisted via `localStorage`) to every dark IDE toolbar across Global Header & Footer and Per-Offer Before & After Checkout editors.

## [8.2.0] - 2026-12-28
### Added
- **Independent Landing Page & Funnel Builder (`8. Scripts & Custom CSS` Per Offer Funnel):**
  - Added a dedicated **8. Scripts & Custom CSS** tab inside every Offer Funnel editor powered by the full VS Code One Dark Pro CodeMirror IDE (`Wrap`, `Copy`, `Expand` fullscreen, modal-confirmed `Clear`, live `Ln/Col`, line count, 200 KB meter, and `+ <style>`, `+ <script>`, `+ <section>`, `+ <noscript>` snippet helpers).
  - Added **Before Checkout** (renders directly at the top of the offer's checkout form) and **After Checkout** (renders directly at the bottom of the offer's checkout form) fields per individual offer funnel, supporting full HTML landing sections, `<style>` CSS, `<script>` tags, and smart bare CSS/JS auto-wrapping via `WCIPC_Custom_Scripts::render_offer_snippet()`.
  - Added **Independent Blank Canvas Mode** (`templates/canvas.php` & selectable `WocomPilot Blank Canvas` page template) per Offer Funnel so standalone landing pages hide theme headers, navbars, page titles, sidebars, and footers while preserving `wp_head()`, `wp_footer()`, Meta/TikTok Pixels, Incomplete Orders capture, Fraud Shield, and Global/Per-Funnel scripts.
  - Added `Canvas` and `Scripts & CSS` status chips on the Offer Funnels table and expanded JSON Funnel Export/Import (`WCIPC_Exporter`) to bundle, sideload referenced images inside `before_checkout_code` / `after_checkout_code`, and restore per-offer custom landing code across sites safely (`unfiltered_html` + `manage_options` guarded).

## [8.1.8] - 2026-12-27
### Fixed
- **Prevent Activation & Dashboard Critical Errors Across Hosting Setups:**
  - Eliminated infinite recursion between `WCIPC_Incomplete_Orders::create_table()` and `maybe_migrate_legacy_table()` on stores with pre-existing `incomplete_orders` tables or older MySQL/MariaDB versions rejecting two `DATETIME DEFAULT CURRENT_TIMESTAMP` columns, added explicit missing-column `ALTER TABLE` upgrades, and replaced `'0000-00-00 00:00:00'` comparisons with strict `NO_ZERO_DATE`-safe SQL.
  - Added early duplicate/legacy plugin detection in `wocompilot.php` (`WCIPC_VERSION` / `WCIPC_License`) to prevent fatal class redeclaration crashes if an older plugin folder is still active.
  - Deferred `plugin-update-checker` (`v6.0`) startup to `plugins_loaded` inside a `\Throwable`-guarded block with `PHP >= 7.4`, `puc_is_slug_in_use-wocompilot`, and `Parsedown::instance()` compatibility checks.
  - Fixed PHP 7.2 compatibility (`array_key_first()` in `WCIPC_Pixel`), missing `ext-mbstring` fallback (`mb_strlen()` in `WCIPC_Admin`), and PHP 8+ `count()` array checks.

## [8.1.7] - 2026-12-27
### Fixed
- **Prevent Unwanted "Dhaka" / Store Base Address Injection:** Removed automatic store `base_state`, `base_city`, and `base_postcode` population from `WCIPC_Checkout_Customizer::ensure_customer_address_defaults()` and `WCIPC_Checkout_Customizer::sync_posted_checkout_address()`, cleared stale/base location fields when disabled (`billing_state`, `billing_city`, `billing_postcode`), and prevented store-base defaults from pre-filling uninitialized guest checkout fields (`filter_checkout_location_value()`).

## [8.1.6] - 2026-12-27
### Fixed
- **Admin Bar Shortcut Background:** Added `background: #00000000!important;` on `li#wp-admin-bar-wcipc-edit-offer-funnel` (and `#wpadminbar li#wp-admin-bar-wcipc-edit-offer-funnel`) in `WCIPC_Frontend::print_admin_bar_edit_offer_styles()` so theme or third-party admin bar CSS cannot tint the "Edit Offer Funnel" menu item.

## [8.1.5] - 2026-12-27
### WordPress.org Plugin Check Compliance
- Standardized plugin directory (`wocompilot/`), main bootstrap file (`wocompilot.php`), and text domain (`wocompilot`) across all PHP files and added `languages/index.php`.
- Removed custom third-party plugin updater (`includes/class-wcipc-updater.php`).
- Updated `readme.txt` (`Tested up to: 7.2`, `Stable tag: 8.1.5`, 5 tags).
- Resolved all 1,303 automated scan issues: text domain unification, 52 `translators:` comments, ordered placeholders, output/exception escaping, `wp_delete_file()`/`WP_Filesystem::move()`, `wp_enqueue_style()`, and trusted `$wpdb->prefix` HPOS queries while keeping all features intact.

## [8.1.4] - 2026-12-26
### Improved
- **Auto-Hide Zero-Cost / Free Shipping Shipment Selection:** Automatically hides `tr.woocommerce-shipping-totals` in checkout Order Review whenever every available shipping rate in the package has `cost + tax <= 0` (including Flat Rate methods priced at 0 via a Free Shipping class or native `free_shipping` packages).
- **Dynamic Mixed-Cart & Upsell Support:** When a customer adds or combines any product with a shipping charge > 0 (main offer swap or upsell checkbox), `?wc-ajax=update_order_review` recalculates rates and immediately displays the Shipment selection cards again. Works with zero FOUC across both modern browsers (`:has()`) and legacy mobile WebViews (AJAX fragment class + `frontend.js` sync) without breaking WooCommerce order submission.

## [8.1.3] - 2026-12-26
### Improved
- **Professional Dark IDE Code Editor (`Header & Footer`):** Upgraded both Header and Footer injection fields into sleek dark IDE editor windows styled after VS Code One Dark Pro (`#0d1117` canvas, `#090d14` full-height line-number gutter, WocomPilot orange cursor & active line highlight, full HTML/CSS/JS syntax token palette, and custom dark scrollbars).
- **IDE Window Chrome & Live Status Bar:** Added macOS-style window header with file/hook tabs (`header-scripts.html <head>`, `footer-scripts.html </body>`), quick-insert snippet buttons, live `Wrap` toggle, `Copy`, `Expand` fullscreen mode (`Esc` to exit), modal-confirmed `Clear`, and bottom status bar displaying live `Ln/Col`, total lines, and KB usage.
- **CodeMirror Layout & Config Fix:** Fixed fixed-height scrolling (`300px` standard / `100%` fullscreen) and disabled noisy HTMLHint lint gutters on mixed third-party tracking scripts.

## [8.1.2] - 2026-12-26
### Improved
- **Cleaner Sidebar Count Placement:** Moved the live funnel count badge from the top-level `WocomPilot` admin menu item to the `Offer Funnels` submenu item (`.wcipc-sub-badge--offers`).
- **Prominent Inline Edit Funnel Button:** Brought `Edit Funnel` out of the 3-dot (`⋮`) row actions dropdown and placed it directly after the Shortcode copy box as an interactive warm-orange pill button (`.wcipc-edit-funnel-btn`), leaving `Export (.json)`, `Duplicate`, and `Delete` neatly inside the 3-dot menu.

## [8.1.1] - 2026-12-26
### Improved
- **Compact Topbar 3-Dot Dropdown:** Moved `License Active` and `Support` into a clean 3-dot (`⋮`) dropdown menu on the top right with a live green/red status indicator dot, freeing horizontal space so `Protection` and all other navigation tabs stay fully visible.
- **Global Unsaved Changes Protection:** Enabled the WocomPilot `Unsaved Changes` confirmation modal, topbar `Unsaved` status pill, and `beforeunload` browser guard across all 7 panels (Offer Editor, Product Checkout, Catalog & Shop, Incomplete Orders Settings, Pixel Setup, Header & Footer Scripts/CSS with CodeMirror change detection, and Protection & General Settings).
- **Updated Plugin URL:** Updated `Plugin URI`, `Author URI`, and `WCIPC_Updater` metadata links to `https://WocomPilot.netlify.app/`.

## [8.1.0] - 2026-12-26
### Added
- **Custom Header & Footer Scripts / CSS Studio (`WCIPC_Custom_Scripts`):** New dedicated `Header & Footer` tab in the WocomPilot top navigation bar and WordPress sidebar submenu.
- Inject custom JavaScript, tracking snippets, verification `<meta>`/`<link>` tags, and CSS directly into site `<head>` (`wp_head`) and custom scripts into site footer before `</body>` (`wp_footer`).
- Smart bare-code auto-wrapping safely wraps raw CSS in `<style>` and raw JS in `<script>` if pasted without HTML tags, while outputting complete HTML snippets verbatim.
- Built-in WordPress CodeMirror syntax highlighting (conditionally loaded only on the `Header & Footer` tab), quick-insert snippet buttons, injection scope selector (`Sitewide`, `Exclude Checkout & Thank You`, `WocomPilot Funnels Only`), master ON/OFF switch, and optional admin-skip toggle.
- Hardened security & performance: requires `manage_options` + `unfiltered_html` + nonce verification, stored with `autoload = no`, skipped in `wp-admin`/AJAX/REST/Cron/Elementor preview, and cleaned up on opt-in uninstall.

## [8.0.1] - 2026-12-26
### Security
- Hardened `WCIPC_Protection::get_client_ip()` to trust `CF-Connecting-IP` and `X-Forwarded-For` only behind verified Cloudflare edge ranges or trusted private reverse proxies.
- Enforced signed submit-timer presence on WocomPilot checkouts when honeypot + minimum submit timer are active.
- Guarded wildcard IP blocklist rules against broad `*` patterns locking out all customers.
- Restricted `wcipc_is_dev_site` filter override to `local`/`development` WordPress environments only.
- Added per-IP rate limiting, input/array bounds, and same-host URL checks on public AJAX endpoints (`wcipc_save_incomplete_order`, `wcipc_send_capi`, `wcipc_send_tt_eapi`), plus global `pixel_enabled` enforcement.
- Moved Meta CAPI `access_token` from URL query string to JSON body and explicitly enforced `sslverify => true` on Meta & TikTok server API calls.
- Prevented CSV formula injection (`=`, `+`, `-`, `@`) in Incomplete Orders CSV export.
- Hardened `WCIPC_Exporter::strip_unsafe_html()` with randomized `<style>` placeholders and CSS XSS filters.
- Switched `frontend.js` variation price HTML rendering to inert document parsing with inline event-handler stripping.

### Fixed
- Fixed malformed 6-argument `get_option()` call in `uninstall.php` and guarded shared `incomplete_orders` table deletion behind `wcipc_drop_shared_incomplete_orders_table` filter.
- Fixed HTML entity double-escaping in WooCommerce Store API / Block Checkout error responses.
- Upgraded Sodium `catch ( Exception $e )` blocks to `catch ( \Throwable $e )` for PHP 8+ compatibility.
- Cleaned up orphaned `_wcipc_*` post meta when an offer's landing or Thank You page is reassigned.
- Added 15-second failsafe unlock for `checkoutSubmitting` button lock in `frontend.js`.

### Performance
- Replaced full-table scan in `WCIPC_Incomplete_Orders::get_pending_count()` (previously running on every `wp-admin` page load) with a 5-minute cached indexed `COUNT(*)` query.
- Added `KEY session_token (session_token)` index to `incomplete_orders` and version-gated `ensure_table_exists()` to skip runtime `SHOW TABLES`/`SHOW COLUMNS` queries.
- Scoped `WCIPC_Offers::index_post_checkout_meta()` cache invalidation strictly to changed `page` posts and joined `wp_posts` in `get_excluded_nav_page_ids()`.
- Bounded admin page selector `get_posts()` queries (`posts_per_page => 500`, `no_found_rows => true`, disabled meta/term cache priming).
- Eliminated redundant `WC()->cart->calculate_totals()` during Catalog Buy Now redirects and chunked bulk lead deletions in batches of 500.

## [8.0.0] - 2026-12-25
### WocomPilot Pro Rebrand, Complete Meta + TikTok Pixel Suite, Unique CRM Incomplete Orders & Checkout Speed Optimization
- **Rebranded to WocomPilot:** Updated plugin identity, dashboard header, sidebar menu, Elementor widgets, and docs to **WocomPilot** with a custom calligraphic **"W"** SVG icon (`assets/images/logo.svg` & `assets/images/menu-icon.svg`), keeping internal directory slug, option keys, shortcodes, JSON compatibility, and Ed25519 licensing 100% seamless.
- **Unified Pixel Setup (Meta Pixel Pro + TikTok Pixel Pro):** Renamed panel to **Pixel Setup** (Global & Offer Funnel Tab 7) and added full **TikTok Pixel (`ttq.instance`) + TikTok Events API v1.3** (`/open_api/v1.3/event/track/`), automatic 30-day `ttclid` & `_ttp` attribution capture, SHA-256 Advanced Matching (Meta & TikTok), Catalog Content ID selector (ID vs SKU), granular per-event toggles, optional legacy `CompletePayment`, 1-click live Test Event buttons (`wcipc_test_pixel_capi`), and strict independent Funnel-First override (Global pixel fires ONLY if funnel pixel is missing/OFF/empty).
- **Unique Incomplete Orders + CRM Sync:** Enforced table-wide unique phone deduplication on `{$wpdb->prefix}incomplete_orders` (updating richer details in place, skipping identical duplicates), added 1-click **Remove Duplicates** button & live CRM Sync status banner compatible with `dizara-order-sync-api`.
- **Checkout & Product Switching Speed Optimization:** Replaced 150-order `wc_get_orders()` hydration in `WCIPC_Protection` and `WCIPC_Incomplete_Orders` with single-query indexed HPOS/Legacy SQL (`< 2ms`), added a minimal `?wc-ajax=update_order_review` bootstrap fast-path, suppressed redundant cart cookie/total recalculations during swaps, removed the 40ms JS swap delay, and memoized post-order cleanup to execute strictly once.

## [7.17.0] - 2026-12-25
### Dizara / SafeCommerce CRM Incomplete Orders Sync, Bullet-Proof Auto-Remove & Global Meta Pixel Panel
- **CRM Incomplete Orders Architecture Alignment (`WCIPC_Incomplete_Orders`, `assets/js/incomplete-orders-capture.js`):**
  - Switched storage table to `{$wpdb->prefix}incomplete_orders` (exact table queried by `dizara-order-sync-api`'s `GET /wp-json/dizara/v1/incomplete-orders` endpoint) with automatic one-time migration of existing rows from `wcipc_incomplete_orders`.
  - Aligned `created_at` / `updated_at` to UTC/GMT matching `dos_sync_started_at` and CRM `since` cursors, refreshed `created_at` when an incomplete lead receives `name`/`address` updates, and added prompt blur capture on `#billing_first_name`, `#billing_address_1`, and `#billing_phone`.
- **Bullet-Proof Auto-Remove When Order Completes:**
  - Added hidden `wcipc_inc_session_token` checkout input, hooked `woocommerce_checkout_order_created`, `woocommerce_checkout_order_processed`, `woocommerce_store_api_checkout_order_processed`, `woocommerce_new_order`, and `woocommerce_thankyou`, and matched deletes by normalized phone, raw phone, last-10-digit suffix, and session token.
  - Aborted in-flight AJAX captures on `#place_order` mousedown/touchstart/submit and added a 10-minute server-side completion transient lock + recent-order check inside `ajax_save_incomplete_order()` so late `blur` / `beforeunload` `sendBeacon` calls never re-create a completed lead.
- **Global Meta Pixel & Conversions API Studio (`WocomPilot → Meta Pixel`):**
  - Added a dedicated **Meta Pixel** view in both the top navigation bar and left sidebar submenu (with a Meta Blue SVG badge) for configuring a global **Meta Pixel ID**, **Graph API v27.0 CAPI Access Token**, **Test Event Code**, and sitewide `PageView` toggle.
  - Enforced strict pixel resolution (`WCIPC_Pixel::resolve_active_pixel_config()`): when an Offer Funnel has its own Dedicated Pixel enabled with a non-empty Pixel ID, ONLY the funnel pixel fires (Browser + CAPI) and the Global Pixel is strictly suppressed; Global Pixel fires ONLY when funnel pixel is missing/OFF/empty, as well as on Single Product Checkout, Catalog & Shop, and regular storefront pages.

## [7.16.1] - 2026-12-24
### Non-Invasive Full-Funnel Meta Pixel Standard Events Engine
- **Fixed Broken `fbevents.js` Stub Wrapping (`WCIPC_Pixel`, `assets/js/pixel.js`):** Removed `print_early_fbq_observer()` (`Object.defineProperty(window, 'fbq')`), which intercepted Meta's pixel snippet before `.queue`/`.version`/`.loaded` were set on `window.fbq`. Replaced it with a 100% non-invasive 4-layer deduplicator (`performance.getEntriesByType('resource')` inspecting actual `facebook.com/tr/?id=...&ev=...` beacons, `fbq.queue`, `pysOptions`, and inline script inspection).
- **Complete Standard Event Coverage Across All 3 Funnel Systems:**
  - **Offer Funnels:** Fires `PageView` (distinct dedicated pixel), `ViewContent`, `InitiateCheckout`, `AddToCart` (package swap, upsell, or first checkout interaction), validated `AddPaymentInfo`, and confirmed-order-only `Purchase` (browser + deduplicated Graph API v27.0 CAPI with E.164 `8801...` SHA-256 phone hashing, `country`, and `external_id`).
  - **Single Product Page Checkout:** Fires `ViewContent`, `InitiateCheckout`, live-variation & quantity-aware `AddToCart` and `AddPaymentInfo`, and confirmed-order-only `Purchase`.
  - **Catalog & Shop Page Checkout:** Attaches `data-wcipc-pixel` to every Direct Checkout button (Classic & Block Theme) to fire `AddToCart` immediately on "Order Now" click, adds `WCIPC_Catalog::get_checkout_pixel_payload()` supporting both single-item and multi-item Direct Checkout carts (`InitiateCheckout`, `AddToCart`, `AddPaymentInfo`), and fires confirmed-order-only `Purchase`.
- **Prevented Custom Thank You Double-Fire:** Only mirrors `$wp->query_vars['order-received']` for confirmed non-dedicated-pixel orders and loads `pixel.js` directly in footer (`in_footer => true`).

## [7.16.0] - 2026-12-24
### Meta Pixel Deduplication Purification & Catalog Direct Checkout Blank-Page Fix
- **Eliminated Double Pixel Firing (`WCIPC_Pixel`, `WCIPC_Thankyou`, `assets/js/pixel.js`):**
  - Added a lightweight early `wp_head` `fbq` call observer (`window.__wcipcFbqSeen`) so WocomPilot accurately detects events fired by PixelYourSite (static & dynamic), Facebook for WooCommerce, and GTM even after `fbevents.js` drains `fbq.queue`.
  - Added `fbq.getState()` inspection to prevent duplicate `fbq('init')` / `PageView` when a funnel's Dedicated Pixel ID matches the sitewide pixel, deferred distinct dedicated pixel initialization until after sitewide broadcasts finish, and prevented `pys_woo_checkout_order_id` / `pys_is_order_received_page` from double-firing Purchase on dedicated-pixel Thank You pages.
  - Hooked `woocommerce_thankyou` priority 1 (`WCIPC_Thankyou::mark_thankyou_hook_fired`) and checked `did_action( 'woocommerce_thankyou' )` so `woocommerce_thankyou` can never fire twice.
- **Eliminated False `Purchase` & `AddPaymentInfo` on Incomplete/Fake Orders:**
  - Disabled Meta's heuristic `autoConfig` (`fbq('set', 'autoConfig', false, dedicatedPixelId)`) before `init` so button clicks on `#place_order` never trigger synthetic Meta Purchases.
  - Restricted server-side Purchase CAPI and Thank You Purchase payloads strictly to confirmed orders (`processing`, `on-hold`, `completed` with ≥ 1 line item) triggered via `woocommerce_thankyou` and confirmed status transitions (replacing pre-payment `woocommerce_checkout_order_processed`), with `localStorage` + `sessionStorage` refresh protection.
  - Removed blind `#place_order` click tracking for `AddPaymentInfo`; now fires strictly once on `checkout_place_order` only after client-side required fields and phone validation pass.
- **Fixed Catalog & Category "Order Now" Blank Page (`WCIPC_Catalog`):**
  - Removed the one-shot `$direct_page_rendered` flag that returned `''` when SEO plugins, Block Themes, or Elementor pre-evaluated blocks before `<body>`, replacing it with a cached `[wcipc_catalog_direct_checkout]` renderer at `the_content` priority 5 (before `do_blocks` & `wpautop`) plus Elementor and Block Theme fallbacks.
  - Explicitly saved cart & WooCommerce session (`set_session()` + `save_data()` + `nocache_headers()`) before redirect and added self-healing `wcipc_pid` cart restoration on `/checkout/?wcipc_direct=1&wcipc_pid=...` plus graceful fallback to the product page if no published Checkout page exists.

## [7.15.3] - 2026-12-24
### Incomplete Orders Valid BD Number Enforcement & 1-Click Cleanup
- Enforced strict **Valid Bangladeshi Mobile Number Only** filtering (`013`–`019`, exact 11 normalized digits, rejecting invalid lengths like 14-digit typos, letters, fake/repeated/alternating spam patterns, and permanently blocklisted numbers) on both client-side capture (`assets/js/incomplete-orders-capture.js`) and server-side save (`WCIPC_Incomplete_Orders::ajax_save_incomplete_order()`).
- Added a **Capture Valid BD Mobile Numbers Only** toggle in Capture Settings (enabled by default).
- Added a 1-click **Clean Invalid BD (X)** button inside the Incomplete Orders dashboard to remove any previously saved invalid BD rows while keeping valid leads untouched.
- Upgraded deduplication window cutoff to use `DateTimeImmutable` with `wp_timezone()` cleanly.

## [7.15.2] - 2026-12-24
### Full Sidebar Submenu Navigation & Colorful Icon Badges
- Added all 5 WocomPilot top menubar views (**Offer Funnels**, **Product Checkout**, **Catalog & Shop**, **Incomplete Orders**, and **Protection**) to the WordPress left sidebar submenu under **WocomPilot**.
- Added distinct colorful SVG icon badges before every submenu item (Orange Lightning Bolt, Emerald Shopping Bag, Sky-Blue Grid, Rose Cart with live pending badge, and Violet Shield) rendered globally via `admin_head` without `svg-painter.js` distortion, plus matching colorful icon accents on the top menubar.
- Added `WCIPC_Admin::filter_active_submenu_file()` so the currently active view highlights accurately in the WordPress sidebar.

## [7.15.1] - 2026-12-24
### Incomplete Orders Currency, Local Time & Top Menubar Polish
- **Clean Local Store Currency Formatting:** Added `WCIPC_Incomplete_Orders::get_clean_currency_symbol()` and `format_store_money()` to decode HTML entities (`&#2547;&nbsp;` → `৳`) and honor native WooCommerce currency position and separators across **Revenue Ready to Recover**, **Confirmed / Recovered**, cart items, and totals; replaced the hardcoded `$` KPI badge with the store's local currency symbol.
- **Accurate Local Lead Time:** Added `parse_local_datetime_to_utc_ts()` (`DateTimeImmutable` with `wp_timezone()`) plus browser `Intl.DateTimeFormat` local-time rendering on `<time class="wcipc-inc-local-time">` so lead timestamps and blocked attempt times always reflect exact local time even if WordPress General Settings is left on `UTC+0`.
- **Executive Single-Line Top Menubar:** Redesigned `.wcipc-nav` into a crisp, frosted single-line header (`white-space: nowrap`, subtle brand divider, aligned orange `PRO` tag, compact status pills, and smooth horizontal overflow fallback on smaller screens) so navigation items never wrap onto two lines.

## [7.15.0] - 2026-12-24
### Bangladeshi Invalid Phone Pattern Shield & Incomplete Orders Recovery Studio
- **Bangladeshi Common Phone Pattern Protection (`WCIPC_Protection`):** Enabled active BTRC prefix validation (`013`, `014`, `015`, `016`, `017`, `018`, `019`) by default, rejecting non-phone letters/symbols, inactive prefixes (`010`, `011`, `012`), 6+ repeated digits, 7/8 single-digit dominance, 2-digit alternating spam (`01712121212`, `01701010101`), mirrored low-entropy halves, and ascending/descending sequences while auto-normalizing valid `+880` / `00880` / `8800` / 10-digit / Bangla (`০-৯`) numbers before saving orders.
- **Incomplete Orders Auto-Capture Engine (`includes/class-wcipc-incomplete-orders.php`, `assets/js/incomplete-orders-capture.js`):** Protected by the 9th Ed25519-bound cross-module SHA-256 seal (`wcipc_inc_guard`). Stores partial checkouts in `{$wpdb->prefix}wcipc_incomplete_orders` with configurable timer delay, phone-blur capture, `visibilitychange`/`beforeunload` `sendBeacon` capture, same-phone deduplication window, dynamic custom field capture (Size/Color & WocomPilot fields), and automatic removal once a real order is placed.
- **Dedicated Incomplete Orders Studio Dashboard (`WocomPilot → Incomplete Orders`):** Built a modern Deep Orange studio dashboard featuring 4 live KPI cards (Total Captured, Pending Follow-Up, Confirmed/Recovered, Revenue Ready to Recover), status filter tabs (`All`, `Incomplete`, `Hold`, `Confirm`, `Reject`), search & date filters, collapsible Capture Settings drawer, CSV & JSON bulk export, bulk delete, 1-click Fraud Shield blocking, BD operator badges, and prominent clickable phone numbers for both **Direct Call (`tel:`)** and **WhatsApp Call/Chat (`wa.me`)**.

## [7.14.0] - 2026-12-23
### Bullet-Proof Fake & Duplicate COD Order Shield
- **Fixed Why Blocked Numbers & Duplicate Orders Slipped Through:** Removed silent admin bypass (replaced with an explicit **Admin / Shop Manager Testing Bypass** toggle defaulting to OFF), expanded default protection scope to **All WooCommerce Checkouts Sitewide** (including Classic Checkout, Offer Funnels, Single Product, Catalog Direct, CartFlows, and WooCommerce Checkout Blocks / Store API), and added Cloudflare-aware real IP resolution.
- **Multi-Format Phone Normalization & Wildcard/CIDR Blocklists:** Automatically converts Bangla (`০-৯`) and Arabic-Indic (`٠-٩`) numerals to ASCII digits, strips `+880` / `00880` / `8800` prefixes, matches both exact normalized numbers and canonical last-10-digit suffixes, and supports phone wildcards (`01700*`), IP wildcards (`198.51.100.*`), and IPv4 CIDR ranges (`203.0.113.0/24`).
- **Triple-Layer Duplicate Order Cooldowns (Cache-Proof):** Added HMAC-signed HttpOnly **Browser Device Lock Cookie** (`wcipc_order_lock`), **Database-Backed Normalized 10-Digit Phone Cooldown** (`wc_get_orders` + transient, HPOS-compatible), and **Database-Backed IP Cooldown**, each with configurable cooldown minutes (`0` to disable) and custom error messages.
- **Fake Phone Validation, Live Audit Log & 1-Click Order Blocking:** Added junk/repeated-digit phone rejection, optional strict Bangladesh mobile format (`013–019`), a live **Recent Blocked Attempts Log** (last 25 blocked attempts with 1-click block actions), and a **WocomPilot Fraud Shield** quick-block panel inside every WooCommerce Order edit screen.

## [7.13.0] - 2026-12-22
### Preview / Elementor Critical Error Fix & Dashboard Redesign
- Fixed critical error on funnel previews and **Edit with Elementor** by preventing double-instantiation of storefront modules on `action=elementor`, skipping `WCIPC_Pixel::output_pixel_runtime()` inside Elementor preview mode, wrapping pixel runtime in `try/catch (\Throwable)`, and removing `?? false` inside `empty()` in `WCIPC_Offers`.
- Sorted **Offer Funnels** newest-first (`krsort`) so newly created and imported funnels appear at the top.
- Converted the Offer Editor 7-tab bar into a sticky left-side vertical sidebar (`.wcipc-editor-shell`).
- Added live `38x38px` product thumbnails to the left of each product selector (with AJAX live-update via `wcipc_get_product_thumb`) and moved **+ Add Product Option** directly below the product rows.
- Made `.wcipc-bottom-bar` sticky (`position: sticky; bottom: 0;`) across every editable panel (`Offer Editor`, `Product Checkout`, `Catalog & Shop`, and `Protection & Settings`).

## [7.12.0] - 2026-12-22
### Per-Funnel Meta Pixel & Conversions API (CAPI)
- Added optional **7. Meta Pixel & CAPI** panel to the Offer Funnel Editor (`WCIPC_Admin`, `WCIPC_Offers`) with toggles and fields for individual **Meta Pixel ID**, **Token-Based Conversion API**, **Conversion API Access Token**, and **Test Event Code**, plus a `Pixel` / `Pixel + CAPI` badge in the Offer Funnels directory.
- Upgraded `WCIPC_Pixel` and `assets/js/pixel.js` to bootstrap `fbevents.js` on demand, fire isolated `fbq('trackSingle', pixelId, ...)` standard events (`PageView`, `ViewContent`, `InitiateCheckout`, `AddToCart`, `AddPaymentInfo`, `Purchase`), and dispatch non-blocking deduplicated server-side events to **Meta Graph API v27.0** with SHA-256 hashed PII (`ph`, `fn`, `ln`, `em`) and `_fbp`/`_fbc` cookies.
- Preserved automatic fallback to the sitewide default pixel (PixelYourSite / Facebook for WooCommerce / GTM) whenever a funnel has no dedicated pixel enabled.

## [7.11.0] - 2026-12-22
### Import Modal Sizing Fix & Device-Based Catalog Grid Controls
- Fixed oversized Funnel Import modal on laptop screens by constraining `.wcipc-modal--import` to `calc(100vh - 32px)` with a scrollable modal body, sticky footer (`Cancel` / `Import Complete Funnel`), tighter spacing, and a collapsible **Custom Funnel Name (Optional)** toggle.
- Added **Products Per Row — Desktop Grid** (`2–6` columns / Theme Default) and **Products Per Row — Mobile Grid** (`1–3` columns / Theme Default) to `WocomPilot → Catalog & Shop` (`WCIPC_Catalog`), applied cleanly via `loop_shop_columns` and scoped CSS Grid rules for Classic WooCommerce, Elementor, and WooCommerce Block product grids.
- Upgraded **Live Catalog Card Preview** with two-way synced Desktop/Mobile per-row grid pills, a realistic Mobile frame preview, and 6 sample product cards.

## [7.10.3] - 2026-12-21
### Chunked Import Storage & Charset Compatibility Fix
- Fixed `Import session expired. Please upload the JSON file again.` occurring on specific domains with `utf8`/`utf8mb3` MySQL charsets (which silently reject 4-byte emojis inside `wp_options`) or hosting-level persistent object caches (`object-cache.php` / Redis / Memcached).
- Upgraded `WCIPC_Exporter` job staging to write atomically to a `.htaccess`-protected temporary JSON file in `wp-content/uploads/wcipc-import-tmp/` (auto-pruning files older than 2 hours), with a pure-ASCII base64 `wp_options` fallback + explicit `notoptions` object-cache invalidation and write verification.
- Made `_elementor_data` JSON encoding charset-aware (`utf8mb4` vs `utf8`/`utf8mb3`) so 4-byte emojis never cause MySQL to drop Elementor page layouts on older database collations.

## [7.10.2] - 2026-12-21
### Metadata Update
- Updated plugin landing page URL (`Plugin URI`, `Author URI`, and `WCIPC_Updater` homepage/author links) to `https://WocomPilot-xi.netlify.app/`.

## [7.10.1] - 2026-12-20
### Critical Frontend Recursion Hotfix
- Fixed infinite recursion loop (`is_checkout()` → `WCIPC_Single_Product::filter_is_checkout_on_product_page()` → `is_active_context()` → `WCIPC_Catalog::is_direct_checkout_context()` → `is_direct_checkout_page()` → `is_checkout()`) that caused frontend 503 Service Unavailable / PHP critical errors in `v7.10.0`.
- Replaced `is_checkout()` inside `WCIPC_Catalog::is_direct_checkout_page()` with direct page-ID comparison (`get_queried_object_id() === wc_get_page_id( 'checkout' )`) and `$wp->query_vars` endpoint inspection, added re-entrancy guards and memoization, and scoped `WCIPC_Single_Product::filter_is_checkout_on_product_page()` strictly to `is_product()` pages.

## [7.10.0] - 2026-12-20
### Unified Catalog & Single Product Checkout + Thank You Experience
- Wired **Catalog & Category Page Direct Checkout** (`WCIPC_Catalog`) directly into WocomPilot's **Single Product Direct Checkout** form and **WocomPilot Thank You Page** (enabled by default via **Use Single Product Checkout Form & Thank You Page**, works even when single-product-page embedding is off).
- Replaced default Checkout page rendering (including WooCommerce Checkout Blocks) on `?wcipc_direct=1` visits with WocomPilot's centered, mobile-responsive Single Product checkout form (including rearrangeable billing fields, Size/Color custom fields, live `− / +` quantity stepper, Delivery Charge cards, COD note, and Direct Order button).
- Tagged Catalog Direct Checkout orders with `_wcipc_sp_order` and added full **WooCommerce Block Theme Order Confirmation** replacement (`render_block` + `the_content` fallback) in `WCIPC_Thankyou` so WocomPilot's Thank You page displays identically across Classic, Elementor, and Block themes.

## [7.9.0] - 2026-12-20
### Catalog & Category Page Customizer + Direct Checkout Buttons
- Added `includes/class-wcipc-catalog.php` protected by the 8th cross-module SHA-256 license seal (`wcipc_cat_guard`).
- Added a dedicated **Catalog & Shop** studio tab in the WocomPilot dashboard with a live Desktop/Mobile 2-card preview.
- Supports converting Shop, Category, Tag, and Product Grid "Add to Cart" buttons into Direct Checkout buttons with two destination modes: Instant Buy Now straight to WooCommerce Checkout (`?wcipc_buy_now=ID` with optional cart replacement) or directly to the Product Page Direct Checkout Form (`#custom-direct-checkout-wrapper`).
- Added full visual controls for Direct Checkout button text (Simple & Variable), colors, hover colors, font size, weight, padding, border radius, and full-width toggle; Product Title colors, desktop/mobile font sizes, weight, and 2-line clamp; Product Price & old strikethrough price colors, desktop/mobile font sizes, and weight; Sale badge colors; and optional card centering, border, and hover shadow.
- Works across classic WooCommerce archive loops, Elementor product grids, and WooCommerce Block themes (`woocommerce/product-button`).

## [7.8.3] - 2026-12-20
### Hotfix
- Fixed `Undefined constant "PHP_URL_EXTENSION"` typo (corrected to `PATHINFO_EXTENSION`) in `WCIPC_Exporter::remap_elementor_node()`, which caused Elementor landing page finalization to abort on PHP 8+.

## [7.8.2] - 2026-12-20
### Crash-Proof Chunked AJAX Funnel Importer
- Fixed WordPress Critical Errors (PHP timeout / memory exhaustion / uncaught `WC_Data_Exception`) when importing large Elementor landing pages across domains by replacing single-request image sideloading with a 4-stage Chunked AJAX pipeline (`wcipc_import_init` → `wcipc_import_media_batch` [2 images/batch] → `wcipc_import_products_batch` [5 products/batch] → `wcipc_import_finalize`).
- Reduced import memory & CPU usage by 80%+ by skipping unneeded WooCommerce/theme intermediate crop sizes on Elementor-only landing page images while preserving full-resolution originals.
- Wrapped every WooCommerce product setter, remote image download, and Elementor cache call in `try / catch ( \Throwable )`, and added a live progress bar inside the Import Funnel modal.
- Finalization now runs in under 1 second with zero network calls, guaranteeing `_elementor_data` and `offer_page_id` / `thankyou_page_id` links are always written completely.

## [7.8.1] - 2026-12-20
### Elementor Import Design & Funnel Association Fixes
- Fixed broken Elementor landing page styling after JSON import by removing premature empty CSS compilation inside `admin-post.php`, clearing `_elementor_css`, `_elementor_element_cache`, `_elementor_page_assets`, and Elementor's in-memory Document cache so Elementor compiles complete CSS on the first frontend load.
- Normalized empty Elementor `settings` arrays to JSON objects (`{}`), added `JSON_INVALID_UTF8_SUBSTITUTE` when writing `_elementor_data`, exported/restored `_elementor_controls_usage`, and preserved safe `<style>` blocks when sanitizing HTML widgets.
- Fixed imported landing pages losing their funnel association and checkout styling by pausing `index_post_checkout_meta()` during `wp_insert_post()`, never clearing `_wcipc_has_checkout` on linked pages, checking `_wcipc_linked_offer_id` first in `detect_instant_checkout_page()`, adding a direct `frontend.css` fallback in `render_shortcode()`, and replacing `get_pages()` array status queries with `get_posts()` in the admin Offer Editor.

## [7.8.0] - 2026-12-20
### Complete Elementor Landing Page Export & Import Fixes
- Added automatic discovery (`resolve_export_landing_page_id` & `resolve_export_thankyou_page_id`) so offers always export their associated Elementor landing page and Thank You page even if linked only by shortcode, Elementor widget, or title.
- Upgraded `export_page()` to read Elementor's native Document API as fallback, preserve `_wp_page_template`, `_elementor_page_settings`, `_elementor_custom_css`, and safe theme page-layout meta, and guard UTF-8 encoding with `JSON_INVALID_UTF8_SUBSTITUTE`.
- Raised `MAX_JSON_DEPTH` from `24` to `128` (fixes deeply nested Elementor Flexbox/Container pages failing `json_decode`), raised media budget to `120` images / `100 MB`, and added WebP/AVIF magic-byte validation.
- Added a **Publish Imported Landing & Thank You Pages** toggle in the Import modal, updated dashboard page checks to show both published and draft pages cleanly, rewrote bare `[custom_product_checkout]` shortcodes & `http`/`https`/`www` media URLs in Custom HTML widgets, and regenerated per-page Elementor CSS immediately on import.

## [7.7.0] - 2026-12-20
### Hardened Ed25519 Licensing & Server-Gated Updates
- Removed all legacy Google Sheet CSV code, `SIGNING_SALT`, `CIPHER_KEY`, and XOR obfuscation tokens.
- Hardcoded the Cloudflare Worker API endpoint (`https://WocomPilot-license.bellal24hr.workers.dev`) and 32-byte Ed25519 Public Key directly as `private const` inside `WCIPC_License` (blocking `wp-config.php` override).
- Added full Ed25519 detached signature verification using native PHP `ext-sodium` with automatic fallback to WordPress core's `sodium_compat`.
- Re-bound all 7 cross-module SHA-256 seals (`ADM`, `CORE`, `CUST`, `TY`, `EXP`, `SP`, `UPD`) to the hardcoded Worker URL and Public Key.
- Encrypted stored license keys at rest using `sodium_crypto_secretbox` keyed with `wp_salt('auth')`.
- Added `includes/class-wcipc-updater.php` for 1-click WordPress automatic updates gated behind Cloudflare Worker `/update`.

## [7.6.0] - 2026-12-20
### Rebrand & Visual Identity
- Rebranded the plugin to **WocomPilot** across the WordPress dashboard, sidebar menu, Elementor widgets (`WocomPilot Offer Checkout` & `WocomPilot Thank You`), notices, and JSON exporter (keeping backward compatibility for legacy `.json` imports, shortcodes, database options, and active licenses).
- Replaced `assets/images/logo.svg` and `assets/images/menu-icon.svg` with the new Deep Orange stylized **F** monogram icon.

## [7.5.2] - 2026-12-20
### Dashboard UX & Theme Header Fix
- Removed the confusing Checkout Block Compatibility Note admin banner.
- Grouped Edit, Export, Duplicate, and Delete row actions into a viewport-aware 3-dot collapsible dropdown menu with icons and added a confirmation alert modal for Export.
- Compacted the Shortcode column (`190px`) to give significantly more width to Offer & Funnel Steps and Products & Badges.
- Automatically excluded WocomPilot funnel landing pages and Thank You pages from auto-generated theme default navigation menus (`core/page-list`, `wp_list_pages`, `wp_page_menu`) with cached IDs so theme headers stay clean and unbroken.

## [7.5.1] - 2026-12-19
### Hotfix
- Fixed unescaped quote / regex syntax error in `WCIPC_Offers::index_post_checkout_meta()` (lines 44 & 57) that caused a WordPress critical error on upgrade.

## [7.5.0] - 2026-12-19
### Critical Bug Fixes
- Fixed infinite recursion in `WCIPC_Thankyou::ensure_thankyou_style()` that caused PHP fatal errors when Thank You CSS was not inlined.

### Security Hardening
- **Product & Upsell Allowlist (S1):** Added server-side offer allowlists (`get_allowed_ids_for_offer()`) and single-product session/signature validation so visitors cannot inject unauthorized product or variation IDs into the cart.
- **Trusted Offer ID (S2):** Signed `wcipc_offer_id` with a session-bound HMAC token (`wcipc_offer_sig`) to block cross-offer form rule tampering.
- **Server-Side Custom Field Validation (S3):** Enforced `required` across all field types (`select`, `radio`, `wcipc_radio_icon`, `text`, `textarea`), validated option values against offer allowlists, and enforced 200/1000 character length limits.
- **COD Abuse & Bot Protection (S4):** Added `WCIPC_Protection` with honeypot, signed render timer, per-IP & per-phone rate limiting, duplicate-order guard, phone/IP blocklists, and `wcipc_verify_captcha` filter.
- **Dead Endpoint Removal (S5):** Removed unused `wp_ajax(_nopriv)_instant_swap_checkout_product` hooks and `ajax_swap_product()`.
- **Import Hardening (S6):** Added JSON schema/depth/count validation (max 100 products, 50 images), 5 MB/image & 40 MB total download budgets, `wp_safe_remote_get()` SSRF redirect checks, `wp_kses_post` HTML sanitization for users without `unfiltered_html`, and draft-by-default page imports.
- **Thank You Privacy (S7):** Added `Referrer-Policy: strict-origin-when-cross-origin`, `noindex`/`nofollow`, `nocache_headers()`, and 20/hr IP rate limiting on invalid order keys.
- **Editor Standards (S8):** Removed custom Plugin File Editor hijack in favor of standard `DISALLOW_FILE_EDIT`.

### Licensing & Reliability
- Removed all synchronous outbound HTTP calls from visitor page views and `is_active()`.
- Added WP-Cron transient lock, exponential backoff, 7-day lease + 14-day network grace, dev-domain whitelist, masked license key UI, and optional Ed25519 HTTPS API support so temporary outages never stop live customer checkouts.

### Performance, Privacy & Lifecycle
- Switched all `wcipc_*` options to `autoload = false` with one-time `wcipc_db_version` migration and `wp_cache` caching.
- Indexed `_wcipc_has_checkout` at `save_post` / `elementor/document/after_save` time to eliminate runtime Elementor JSON scanning.
- Replaced eager `require_once` loading with context-aware `spl_autoload_register`.
- Scoped `woocommerce_checkout_redirect_empty_cart` and `woocommerce_checkout_update_order_review_expired` to WocomPilot checkouts only.
- Added `uninstall.php` with opt-in cleanup toggle, missing WooCommerce notice, Cart/Checkout Blocks declaration, Meta Pixel admin toggle & WP Consent API support, `readme.txt`, and `CHANGELOG.md`.
