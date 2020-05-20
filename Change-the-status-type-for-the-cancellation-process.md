It is enough to add the status of the command that the plugin will have to cancel during its controls.
Just paste this snippet into your functions.php file

<pre>
function woa_custom_statustocancel_hook( $status ) {
	// More explication on WooCommerce status : https://docs.woocommerce.com/document/managing-orders/
	$status[] = 'pending';
	$status[] = 'on-hold';
	$status[] = 'processing';
	//$status[] = 'completed';
	//$status[] = 'refunded';
	//$status[] = 'failed';

	return $status;
}
add_filter( 'woo_cao_statustocancel', 'woa_custom_statustocancel_hook', 10, 1 );
</pre>

