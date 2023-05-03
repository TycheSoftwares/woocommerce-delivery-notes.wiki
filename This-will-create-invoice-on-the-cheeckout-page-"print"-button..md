function change_print_invoice( $order ) {
	$type = 'invoice'; //This can be modified into delivery notes and receipts.
	return $type;
}
add_filter( 'wcdn_theme_print_button_template_type_arbitrary', 'change_print_invoice', 10 );