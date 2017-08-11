I'm creating this page for those willing to help debug ubercart. Right now there is an issue with the port of all the entity stuff to the new way of dealing with it in Backdrop (my ignorance on this....).

To test it:

1. pull this branch: https://github.com/robertgarrigos/ubercart/tree/73/still-entity-related-bugs
2. install ubercart core modules (and the dependencies: pull latest [rules](https://github.com/backdrop-contrib/rules) and [entity_metadata_wrapper](https://github.com/backdrop-contrib/entity_metadata_wrapper) form git)
3. go to /admin/store/settings/cart and check the 'Default cart form' pane (there is a minor bug to fix about this: https://github.com/robertgarrigos/ubercart/issues/71. Don't bother right now)
4. create a product: /node/add/product
5. go to the product page (/node/3 on a new backdrop install) and add it to the cart
6. see the logs ;-)

Basically, the product is not added to the cart because the UcCartItem class (in uc_cart.controller.inc file) is not well enough. Also other order classes in uc_order.controller.inc file need to be checked out.

Thanks for your help.

UPDATE: cart is (sort of) working now with latest commit to 73/still-entity-related-bugs, but still doesn't show, although it's being registered to database.

Follow this issue (https://github.com/robertgarrigos/ubercart/issues/73) if your are helping on this. Thanks!

__UPDATE__: it looks like we have this fixed now, thanks to @docwilmot. Big thanks!!
