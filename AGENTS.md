# MageSuite_FreeGift

## Overview

- Module: `MageSuite_FreeGift`
- Namespace: `MageSuite\FreeGift`
- Package: `creativestyle/magesuite-free-gift`
- GitLab repo: `magesuite/free-gift`
- Project: reusable MageSuite module
- Depends on:
  - `Magento_SalesRule`: the two new rule actions, the discount validator pool, rule conditions
  - `Magento_Sales`: order items of reorder / instant purchase
  - not declared in `module.xml` but used: `Magento_Quote`, `Magento_Checkout` (cart model, session, cart controllers), `Magento_CatalogInventory` (preference on `QuoteItemQtyList`), `Magento_Catalog`, `Magento_ConfigurableProduct` (gift that is a child of a configurable), `Magento_InventorySalesApi` (stock of the gift)
  - `magesuite-instant-purchase` (optional): dispatches `magesuite_instant_purchase_order_items_resolved`
- Admin config: none; the gift fields are in the cart price rule form (Actions fieldset)
- Config reader: none

## Summary

Adds two cart price rule actions, "Add a gift" (`add_gift`, one gift set per matching cart item, multiplied by its qty) and "Add a gift once" (`add_gift_once`, one gift set per cart), which add the rule's gift SKUs to the cart as separate items with a configurable percentage discount (default 100%) and qty. Gifts are removed when the owning item, the coupon or the rule conditions go away, their qty is clamped to what the rule grants on every totals collection, and they are excluded from other cart rules, cart merging, reorder and instant purchase. It also adds rule conditions "SKU in cart", "Price including tax" and "Subtotal including tax", and validates gift SKUs on rule save.

## Features

### 1. Gift rule actions and gift line creation

- Entry: `SalesRule/Action/GiftAction.php` (`add_gift`) and `GiftOnceAction.php` (`add_gift_once`), registered in `CalculatorFactory` `discountRules` (`etc/di.xml`); options added to the admin dropdown by `Plugin/SalesRule/Model/MetadataValueProvider.php` (adminhtml `di.xml`)
- Driver: `Observer/AddGiftsAfterCollectingTotals.php` on `sales_quote_collect_totals_after` (global) -> `Model/SalesRuleCalculator.php::processAllItems()`
- DB: `salesrule.gift_skus`, `gift_skus_discounts`, `gift_skus_qty` (comma-separated, matched by position, `view/adminhtml/ui_component/sales_rule_form.xml`); `quote_item.is_gift`
- Logic:
  - Magento's own discount pass gets `calculate()` without `$process`, so the action only preserves the existing discount; gifts are added only from the calculator after totals
  - per item and rule: `canApplyRule()` (discount allowed, `Utility::canProcessRule`, rule actions validate the item or one of its children); if not, gift lines of that item+rule are deleted
  - gift line = `$quote->addProduct()` with item options `original_product_sku`, `rule_id`, and `gift_added_once` for `add_gift_once`; `custom_price` = final price minus discount % (incl. tax when `tax/calculation/price_includes_tax`), 0 for 100%; configurable children are added via their parent with `super_attribute`
  - qty capped by MSI stock-index quantity of the website's stock minus qty of that product already in the cart (`Service/Cart.php::determineQty()`); 0 means the gift is skipped silently
  - a rule adds gifts only once per quote (`ruleWasAlreadyUsed()` checks any line with its `rule_id`); the rule ID is written into the owning item's `applied_rule_ids`, which marks "already applied"
- Gotchas:
  - `processAllItems()` calls `collectTotals()` once more only when item qty / applied rules / deleted state changed (HAAR-5511, TTFB); the `isProcessed` flag lives on the shared calculator, so this happens at most once per request
  - gift SKU lists are split on `,` without trimming: `SKU1, SKU2` fails the SKU validation and the product lookup
  - a gift line whose rule is no longer among the active rules is deleted in `process()` (IPET-3598, orphaned "add once" gift kept a 0-value cart)
  - exceptions while adding a gift are only logged (`Psr\Log`), the cart continues without the gift
  - theme-creativeshop `Magento_Checkout/templates/cart/item/default.phtml` reads `getIsGift()` for the free badge

### 2. Gifts kept out of regular rules and applied rule IDs

- Entry: `SalesRule/Validator/GiftItemExcluder.php` in `Magento\SalesRule\Model\Validator\Pool` `discount` validators; `Plugin/DisableSettingAppliedRuleIds.php` on `RulesApplier::applyRules` (before/after) and `setAppliedRuleIds` (around), global
- Logic:
  - items with option `original_product_sku` get no cart rule discount
  - gift rule IDs are stripped from the result of `applyRules()`; the module sets them on the item itself
  - `setAppliedRuleIds` no longer writes an empty set onto the item (keeps the gift rule IDs added by the action)

### 3. Removal of gifts when the cart changes (BRH-1005, HAKA-1108, IPET-3598)

- Entry: `etc/events.xml` (global): `Observer/DeleteItemFromCart.php` (`sales_quote_remove_item`), `Observer/ResetGiftItems.php` (`sales_quote_collect_totals_before`), `Observer/DisableMergingGifts.php` (`sales_quote_merge_before`), `Observer/RemoveCouponRelatedGift.php` (`controller_action_predispatch_checkout_cart_couponPost`); `Plugin/Quote/Model/CouponManagement/RemoveCouponRelatedGift.php` before `CouponManagement::remove` (REST)
- Logic:
  - removing an item deletes its gifts (per applied rule ID or per gift `rule_id` option); deleting an `add_gift_once` gift also strips that rule ID from all items, so it can be re-added
  - an owning item whose qty changed (vs `origData`) loses its gifts and applied rule IDs; they are re-added after totals with the new qty; runs once per quote object (`gift_items_reseted` flag) and only for shipping addresses
  - login cart merge: when both guest and customer cart hold gifts, the customer cart's items are dropped and a notice is shown
  - any coupon post / REST coupon removal deletes gift lines of the current coupon's rule (`Service/CouponRelatedGiftRemover.php`); re-added if still valid
- Gotchas:
  - `ResetGiftItems` also tells the `QuoteItemQtyList` preference (`Model/Quote/Item/QuantityValidator/QuoteItemQtyList.php::removeQuoteItem()`) to forget the deleted item, otherwise stock validation counts the deleted gift qty

### 4. Gift qty limits (MGS-5865)

- Why: security report; REST `PUT /V1/carts/.../items` and GraphQL `updateCartItems` could set any qty on a 0-price gift line
- Entry: `Observer/LimitGiftItemQuantities.php` on `sales_quote_collect_totals_before` -> `Service/GiftItemQtyLimiter.php`; `Plugin/Magento/Checkout/Model/Cart/DisallowChangingQtyOfFreeGift.php` before `Cart::updateItems` (global)
- Logic:
  - limiter: per rule, per gift SKU + owning SKU, total qty <= rule qty for that SKU (summed if listed twice), times owning item qty for `add_gift`; excess lines are reduced or deleted; covers every channel
  - cart page plugin: increases above the old qty are allowed only up to the same limit (other lines of the same SKU count, decided qty of lines raised in the same request included); otherwise reset to old qty with error "Quantity of promotional item cannot be increased."; decreases always allowed
  - SKUs compared case-insensitively after trim
- Gotchas:
  - both classes compute the same limit independently; change them together

### 5. Gifts not re-added on reorder or instant purchase (IPET-3799)

- Entry: `Plugin/Quote/Model/Quote/DisableReorderingGifts.php` around `Quote::addProduct` (global, only for full action `sales_order_reorder`); `Observer/RemoveGiftsFromResolvedOrderItems.php` on `magesuite_instant_purchase_order_items_resolved` (`etc/frontend/events.xml`) using `Service/GiftOrderItem.php`
- Logic:
  - an order item is a gift when its `info_buyRequest` has a numeric `custom_price`
- Gotchas:
  - `quote_item.is_gift` is not copied to the order; detection relies on `custom_price`, so a 0% discount gift (no `custom_price`) is reordered, and any item with a `custom_price` from other code is treated as a gift
  - the reorder plugin loads the order by request `order_id` for every `addProduct` call of the request

### 6. Other cart behaviour

- `Plugin/ForceGiftAsSeparateCartItem.php` around `Quote\Item::representProduct`: a gift never merges with a full-price line of the same product
- `Plugin/DisableEditingGifts.php` around `Checkout\Controller\Cart\Configure::execute`: gift lines cannot be configured, redirect to cart with error

### 7. Rule conditions and gift SKU validation (TOYS-843, MGS-5290, TOYS-1364)

- Entry: `Plugin/Rule/Condition/AddQuoteItemSku.php` ("SKU in cart", `quote_item_sku`, reuses the SKU chooser), `AddPriceIncTax.php` ("Price including tax", `price_incl_tax` from the quote item), `AddSubtotalInclTax.php` ("Subtotal including tax", `base_subtotal_total_incl_tax`, address condition) in global `di.xml`; `RenamePriceCondition.php` (adminhtml) relabels `quote_item_price` "Price without tax in cart"
- `Plugin/SalesRule/Model/Rule/ValidateGiftSkus.php` around `Rule::validateData` (sortOrder 100) -> `SalesRule/Validator/GiftSku.php`: all `gift_skus` must exist in `catalog_product_entity`, else "Provided gift SKU does not exist in the catalog."

## Dead code

- `Service/Cart.php::add()`: no caller found (grep in `vendor/creativestyle`, `app/code`)
- `Observer/DeleteItemFromCart.php::processRemovedGiftItem()` body: option `is_gift_from_coupon` (`ITEM_OPTION_COUPON_GIFT`) and session keys `initial_coupon_free_gift_items`, `updated_coupon_gift_count`, `can_increase_coupon_usage` are never set anywhere in `vendor/creativestyle` or `app/code`; it always returns early
- `AbstractGiftAction::PRODUCT_TYPE_FREEPRODUCT`, `APPLIED_FREEPRODUCT_RULE_IDS`: unused
- `ViewModel/GiftOrderItem.php`: no layout or template in `vendor/creativestyle`, `app/code` or `app/design` references it; may be used by a project

## Known inaccuracies

- `module.xml` sequence misses the modules listed under "not declared"; `composer.json` has no `require`
- `Service/CouponRelatedGiftRemover.php::removeRuleFromRelatedItems()` writes the quote's applied rule IDs (minus the coupon rule) onto the owning item instead of the item's own; when the rule ID is not in the list, `array_search` returns `false` and the first ID is removed
- `etc/changelog.xml` is incomplete (last entry TOYS-1553, 2024-11) and mixes version formats (`v1.0.19` without ticket, the DOG-1334 fix); `url` points to GitHub
- `etc/events.xml` observer name `remove_related_gifts` does not match class `DeleteItemFromCart`; plugin name `freeproduct` (adminhtml) does not match `MetadataValueProvider`

## Tests

- `Test/Integration/`: gift creation, discounts, per-item and once rules, removal on item/qty/coupon/subtotal change, reorder and instant purchase exclusion, qty limiter through cart, `CartItemRepository` and GraphQL, gift SKU validation, price-incl-tax condition
- `Test/Unit/Plugin/Magento/Checkout/Model/Cart/DisallowChangingQtyOfFreeGiftTest.php`: qty decision rules of the cart page plugin
- `vendor/bin/phing tests:integration -Dfolder=vendor/creativestyle/magesuite-free-gift/Test/` (run as in `mgs-cli`)
- Not covered: cart merge on login, configure-controller redirect, configurable gift children, stock-capped gift qty
