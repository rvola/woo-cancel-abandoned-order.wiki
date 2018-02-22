Just paste this snippet into your functions.php file

<pre>
function woa_custom_gateways_hook( $gateways ) {
     $gateways[] = 'cod'; // Example for Delivery.
     $gateways[] = 'stripe'; // Example for Stripe.

     return $gateways
}
add_filter( 'woo_cao-gateways', 'woa_custom_gateways_hook', 10, 1 );
</pre>

To find the gateways, just look in the url, the "**section**" field in the administration of your WooCommerce, heading: "**Checkout**"
![New Gateway](https://github.com/rvola/woo-cancel-abandoned-order/raw/master/.github/https://github.com/rvola/woo-cancel-abandoned-order/raw/master/.github/wiki-new_gateway.jpg)
