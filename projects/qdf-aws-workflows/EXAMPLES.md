# Worked Examples

## Review and confirm

In this illustrative scenario, a signed-in shopper asks for two available items. The agent checks the catalog and prepares a draft with the quantity and price. The shopper reviews the proposed order and selects Confirm Order. The confirmation endpoint checks stock again and returns the order ID and remaining stock after committing both changes.

## Stock changes before confirmation

If stock falls below the requested quantity between drafting and confirmation, the transaction rejects the order. The shopper can ask for a new draft based on current availability.

## Retry after a lost response

If the first confirmation committed but the shopper missed the response, repeating the same confirmation returns the saved order and does not decrement stock a second time.

These examples explain the implementation. Source paths and test scope are in the [evidence register](EVIDENCE.md).
