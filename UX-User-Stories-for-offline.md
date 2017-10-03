## Stock availability while offline
The merchant should mark the minimum quantities for products to be available offline. For any other items, we should display "Ask for product" or mark it as unavailable.

## Promo rules
We can support coupon codes but. The decision to make: if we should synchronize hash-codes of coupons with offline (I think not) or to validate codes only while Online (preferred, safer solution).

Next thing is checkout/cart promo rules. I think here we can provide a proxy web method - cart and user data provided at the input and calculated price given at the other side. Will work only while online, but  I think it could be understandable for the user when communicated properly.

## Payments
We should have an option for the merchant to select if:
- only reservations / ask for product option is available while offline,
- only CoD (Cash On Delivery) is available.

As we're not sure about the stock quantities we can send payment link only after the order is confirmed. Which is fine, while we can send and confirm the order only when user is online :)

So, when e-payments should be available we should process them asynchronously, sending payment link via e-mail / SMS

## Catalog synchronization
In MVP: we should download only the parts of products catalog which was synchronized while offline. Standard Service-worker approach

## User-account data
After enabling user accounts (not in MVP) we should download the user data (Addresses, orders history etc) each time users is back - single request, async in service worker
