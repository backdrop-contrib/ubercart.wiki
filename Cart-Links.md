[Cart links](https://ubercart.dev/book-page/cart-links-settings) in Ubercart are specially crafted links that allow you to do a number of things when a customer clicks them:

* Empty the customer's shopping cart.
* Add any quantity for any number of products (while setting attribute if applicable).
* Display a custom message to the user.
* Track the click for display on a store report.
* Redirect to any page on the site.

## Crafting the link

One can view the code for the cart link by going to the Cart Link settings and enabling it (don't do it on live). Then add the product and the "cart action" code will appear in the message (for example, `p30355_q1`). The URL to use takes the form of: `/cart/add/CART_ACTION`, where `CART_ACTION` is `p30355_q1`. The link would look like `https://example.com/cart/add/p30355_q1`. To add more than one item of that product, increase the last number: `https://example.com/cart/add/p30355_q3` for three items. To redirect, add `&destination=` and the page path at the end. For example, to redirect to the cart: `https://example.com/cart/add/p30355_q1&destination=cart`.