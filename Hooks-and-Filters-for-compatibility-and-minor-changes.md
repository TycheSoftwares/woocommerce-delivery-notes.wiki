# Hooks and Filters

### **This will create an "invoice" on the checkout page "print" button.**

```
/**
 * Add this code snippet in the functions.php file of your currently active theme.
 */
 function change_print_invoice( $order ) {
	$type = 'invoice';
	return $type;
 }
 add_filter( 'wcdn_theme_print_button_template_type_arbitrary', 'change_print_invoice', 10 );

```

***

### **This will quickly change the font of the invoice and delivery note.**

```
/**
 * Add this code snippet in the functions.php file of your currently active theme.
 */
function example_serif_font_and_large_address() {
    ?>
    <style>	
            #page {
                font-size: 1em;
                font-family: Georgia, serif;
            }
            
            .order-addresses address {
                font-size: 2.5em;
                line-height: 125%;
            }
    </style>
    <?php
}
add_action( 'wcdn_head', 'example_serif_font_and_large_address', 20 ); 
```

***

### **This will hide the prices on the delivery note.**

```
/**
 * Add this code snippet in the functions.php file of your currently active theme.
 */
function example_price_free_delivery_note() {
    ?>
    <style>
            .delivery-note .head-item-price,
            .delivery-note .head-price, 
            .delivery-note .product-item-price,
            .delivery-note .product-price,
            .delivery-note .order-items tfoot {
                display: none;
            }
            .delivery-note .head-name,
            .delivery-note .product-name {
                width: 50%;
            }
            .delivery-note .head-quantity,
            .delivery-note .product-quantity {
                width: 50%;
            }
            .delivery-note .order-items tbody tr:last-child {
                border-bottom: 0.24em solid black;
            }
        </style>
    <?php
}
add_action( 'wcdn_head', 'example_price_free_delivery_note', 20 );
```

***

### **This will style the receipt when POS is used.**

```
/**
 * Add this code snippet in the functions.php file of your currently active theme.
 */
function example_address_free_receipt() {
    ?>
    <style>
            .content {
                padding: 4% 6%;
            }
            .company-address,
            .order-addresses {
                display: none;
            }
            .order-info li span {
                display: inline-block;
                float: right;
            }
            .order-thanks {
                margin-left: inherit;
            }
            </style>
    <?php
}
add_action( 'wcdn_head', 'example_address_free_receipt', 20 );
```

***

### **This will remove a field from the order info section.**

```
/**
 * Add this code snippet in the functions.php file of your currently active theme.
 * An example that removes the 'Payment Method' field.
 */
function example_removed_payment_method( $fields ) {
    unset( $fields['payment_method'] );
    return $fields;
}
add_filter( 'wcdn_order_info_fields', 'example_removed_payment_method' );
```

***

### **This will add some more fields to the order info section.**

```
/**
 * Add this code snippet in functions.php file of your currently active theme.
 * An example that adds a 'VAT' and 'Customer Number' field to the end of the list. 
 */
function example_custom_order_fields( $fields, $order ) {
    $new_fields = array();
        
    if( get_post_meta( $order->id, 'your_meta_field_name', true ) ) {
        $new_fields['your_meta_field_name'] = array( 
            'label' => 'VAT',
            'value' => get_post_meta( $order->id, 'your_meta_field_name', true )
        );
    }
    
    if( get_post_meta( $order->id, 'your_meta_field_name', true ) ) {
        $new_fields['your_meta_field_name'] = array( 
            'label' => 'Customer Number',
            'value' => get_post_meta( $order->id, 'your_meta_field_name', true )
        );
    }
    
    return array_merge( $fields, $new_fields );
}
add_filter( 'wcdn_order_info_fields', 'example_custom_order_fields', 10, 2 );
```

***

### **This will add the product image into the invoice and delivery note.**

```
/**
 * Add this code snippet in the functions.php file of your currently active theme.
 * An example that adds a 40px large product image.
 */
function example_product_image( $product ) {	
    if( isset( $product->id ) && has_post_thumbnail( $product->id ) ) {
        echo get_the_post_thumbnail( $product->id, array( 40, 40 ) );
    }
}
add_action( 'wcdn_order_item_before', 'example_product_image' );
```

***
### **This will add the variation image to the invoice and delivery note.**

```
/**
 * Add this code snippet in the functions.php file of your currently active theme.
 * An example that adds a 90*70 px large product image.
 */
function example_product_image( $product ) {
	if ( isset( $product->id ) ) {
	    $variation_image_id = $product->get_image_id();
	    echo wp_get_attachment_image( $variation_image_id, array( '90', '70' ) );
	}
}
add_action( 'wcdn_order_item_before', 'example_product_image' );
```

***
### **This will hide the child products in Composite Products.**

```
/**
 * Add this code snippet in the functions.php file of your currently active theme.
 * An example to hide the child products in Composite Products.
 */
function print_invoice_order_item_visible( $order, $item ) {
    if ( ! empty( $item[ 'composite_parent' ] ) ) {
	return false;
    }
	return $order;
}
add_filter( 'wcdn_order_item_product', 'print_invoice_order_item_visible', 10, 2 );
```

***
### **To change the options name in the bulk dropdown action on the orders page**

```
/**
 * Add this code snippet in the functions.php file of your currently active theme.
 * An example to change the Print invoice option name in the bulk dropdown action.
 */
function change_text_of_print_invoice_in_bulk_option(){
	return "Print eBAY";
}
add_filter('wcdn_change_text_of_print_invoice_in_bulk_option','change_text_of_print_invoice_in_bulk_option');

/**
 * Add this code snippet in the functions.php file of your currently active theme.
 * An example to change the Print Delivery Note option name in the bulk dropdown action.
 */
function change_text_of_print_delivery_note_in_bulk_option(){
	return "Print eBAY";
}
add_filter('wcdn_change_text_of_print_delivery_note_in_bulk_option','change_text_of_print_delivery_note_in_bulk_option');

/**
 * Add this code snippet in the functions.php file of your currently active theme.
 * An example to change the Print Receipt option name in the bulk dropdown action.
 */
function change_text_of_print_receipt_in_bulk_option(){
	return "Print eBAY";
}
add_filter('wcdn_change_text_of_print_receipt_in_bulk_option','change_text_of_print_receipt_in_bulk_option');

```
***
### **This will add the Admin notes in the invoices.**

```
/**
 * Add this code snippet in the functions.php file of your currently active theme.
 * An example to add the admin notes in the invoice.
 */
function wcdn_add_admin_notes( $fields, $order ) {
    $new_fields = array();
	$admin_order_notes = wc_get_order_notes( array(
		'order_id' => $order->get_id(),
	) );
	foreach( $admin_order_notes as $admin_order_note ) {
		if ( 'admin' === $admin_order_note->added_by ) {
			$admin_notes[] = $admin_order_note->content;
		}
	}
	if ( $admin_notes ) {
        $new_fields['admin_note'] = array( 
            'label' => 'Admin Note',
            'value' => implode(' <br> ' , $admin_notes )
        );
	}
    return array_merge( $fields, $new_fields );
}
add_filter( 'wcdn_order_info_fields', 'wcdn_add_admin_notes', 10, 2 );
```
***
### **This snippet is for modifying the billing/shipping address.**

```
/**
 * Add this code snippet in the functions.php file of your currently active theme.
 * An example to show the payment method below the billing/shipping address.
 */
function wcdn_billing_address( $billing_address, $order ) {
	$extra_payment_method_field     = $order->get_payment_method();
	$billing_address                = $billing_address . '<br>' . $extra_payment_method_field;
	return $billing_address;
}
add_filter( 'wcdn_address_billing', 'wcdn_billing_address', PHP_INT_MAX, 2 );
function wcdn_shipping_address( $shipping_address, $order ) {
	$extra_payment_method_field     = $order->get_payment_method();
	$shipping_address               = $shipping_address . '<br>' . $extra_payment_method_field;
	return $shipping_address;
}
add_filter( 'wcdn_address_shipping', 'wcdn_shipping_address', PHP_INT_MAX, 2 );

```

***
### **This snippet is for removing the product metadata in the invoices**

```
/**
 * Add this code snippet in the functions.php file of your currently active theme.
 * An example to remove the text metadata field in the invoice.
 */
function example_remove_meta_field( $fields ) {
    unset( $fields['Text'] );
    return $fields;
}
add_filter( 'wcdn_product_meta_data', 'example_remove_meta_field' );

```

### **This snippet is for having different content based on the type of print**
```
function wcdn_before_template() {

	$template_type = wcdn_get_template_type();

	switch ( $template_type ) {
		case 'invoice':
			// code for the customs invoice will go here.
			// exit();
			break;
		case 'delivery-note':
			// code for the custom delivery note will go here.
			// exit();
			break;
		case 'receipt':
			// code for the custom receipt will go here.
			// exit();
			break;
		default:
			# code...
			break;
	}
} 
add_action( 'wcdn_before_template', 'wcdn_before_template' );
```

### **This snippet is for having different content based on the type of print**
```
function wcdn_before_template() {

	$template_type = wcdn_get_template_type();

	switch ( $template_type ) {
		case 'invoice':
			// code for the customs invoice will go here.
			// exit();
			break;
		case 'delivery-note':
			// code for the custom delivery note will go here.
			// exit();
			break;
		case 'receipt':
			// code for the custom receipt will go here.
			// exit();
			break;
		default:
			# code...
			break;
	}
} 
add_action( 'wcdn_before_template', 'wcdn_before_template' );
```

### **This snippet is for Removing the email entry from the receipt printout**
```
/**
 * Add this code snippet in the functions.php file of your currently active theme.
 * Removing the email entry from the receipt printout.
 */
function removed_billing_email( $fields ){
if ( 'receipt' === wcdn_get_template_type() ) {
    unset( $fields['billing_email'] );
    return $fields;
  } else {
    return $fields;
  }
}
add_filter( 'wcdn_order_info_fields', 'removed_billing_email' );
```

### **This snippet is for Removing the title of invoice in the invoice template**
```
/**
* Add this code snippet in functions. php file of your currently active theme.
* Hide invoice title in invoice print.
* For delivery note templete change 'invoice' to 'delivery note'
*/
function hide_print_invoice_title( $title ) {
	if ( strtolower( $title ) === 'invoice' ) {
		return '';
	}
	return $title;
}
add_filter( 'wcdn_document_title', 'hide_print_invoice_title' );
```

### **When shipping method local pickup is selected, show custom text on print invoice instead shipping address.**
```
/**
* Add this code snippet in functions. php file of your currently active theme.
* When shipping method local pickup is selected, show custom text on print invoice instead shipping address.
*/
function custom_modify_shipping_address( $formatted_shipping_address, $order ) {
    $chosen_shipping_methods = $order->get_shipping_methods();
    foreach ( $chosen_shipping_methods as $chosen_shipping_method ) {
        if ( strpos( $chosen_shipping_method, 'local_pickup' ) !== false ) {
            return 'Add your custom note'; // add your custome note here.
        }
    }
    return $formatted_shipping_address;
}
add_filter( 'wcdn_address_shipping', 'custom_modify_shipping_address', 10, 2 );
```

### **This will remove the shop name in the invoice.**
```
/**
 * Add this code snippet in functions.php file of your currently active theme.
 * This will remove the shop name in the invoice.
 */
function remove_company_name_filter( $name ) {
    return '';
}
add_filter('wcdn_company_name', 'remove_company_name_filter', 10, 1);
```

### **This will show the Order ID at the shop area..**
```
/**
 * Add this code snippet in functions.php file of your currently active theme.
 * This will show the Order ID at the shop area.
 */
function show_order_id( $order ) {
    $order_id = $order->get_id();
    echo '<h1> Order ID: ' . $order_id . '</h1>';
}
add_action( 'wcdn_after_branding', 'show_order_id', 10, 1 );
```

### **This adds a 'Billing First and Last name ' field to the end of the order info list.**
```
/**
 * Add this code snippet in functions.php file of your currently active theme.
 * This adds a 'Billing First and Last name ' field to the end of the order info list. 
 */
function add_billing_first_last_name( $fields, $order ) {
    $new_fields = array();
    $billing_first_name = $order->get_billing_first_name();
    $billing_last_name  = $order->get_billing_last_name();

    $new_fields ['billing_name'] = array(
        'label' => 'Billing Name',
        'value' => $billing_first_name . ' ' . $billing_last_name,
    );
    return array_merge( $fields, $new_fields );
}
add_filter( 'wcdn_order_info_fields', 'add_billing_first_last_name', 10, 2 );
```

### **Modified Customer Note title in print invoice.**
```
/**
 * Add this code snippet in the functions.php file of your currently active theme.
 * Modified your Customer Note title in print invoice.
 */
function modify_customer_note_title( $translated_text, $text, $domain ) {
	if ( 'woocommerce-delivery-notes' === $domain ) {
		if ( 'Customer Note' === $text ) {
			// Replace with your desired title.
			$translated_text = 'New Customer Note Title';
		}
	}
	return $translated_text;
}
add_filter( 'gettext', 'modify_customer_note_title', 20, 3 );
```

### **Removing the shipping Via method in shipping price.**
```
/**
 * Add this code snippet in the functions.php file of your currently active theme.
 * Removing the shipping Via method in shipping price.
 * This is WC filter, so it will hide the method in order table.
 */
function custom_shipping_to_display_shipped_via( $shipping, $order ) {
	// Modify the $shipping string to remove 'via' and the shipping method.
	$shipping_method = $order->get_shipping_method();
	$via_position = strpos( $shipping, 'via ' . $shipping_method );
	if ( $via_position !== false ) {
		$shipping_without_via    = substr( $shipping, 0, $via_position );
		$shipping_without_method = rtrim( $shipping_without_via, ' ' );
		$shipping                = $shipping_without_method;
	}
	return $shipping;
}
add_filter( 'woocommerce_order_shipping_to_display_shipped_via', 'custom_shipping_to_display_shipped_via', 10, 2 );
```

### **This will change your "Print:Open print view in browser" Text In email URl.**
```
/**
 * Add this code snippet in the functions.php file of your currently active theme.
 * This will change your Print: Text In email URl.
 */
function change_print_text_in_email_function( $text, $domain ) {
	if ( 'Print:' === $text && 'woocommerce-delivery-notes' === $domain ) {
		return 'Print Invoice/receipt:';  // Modified this with your Text. it will change the Print:.
	}
	return $text;
}
add_filter( 'wcdn_print_text_in_email', 'change_print_url_text_email_function', 10, 2 );

/**
 * Add this code snippet in the functions.php file of your currently active theme.
 * This will change Open print view in browser Text In email URl.
 */
function change_print_view_in_browser_text_in_email_function( $text, $domain ) {
	if ( 'Open print view in browser' === $text && 'woocommerce-delivery-notes' === $domain ) {
		return 'Open print Invoice/receipt view in browser'; // Modified this Text with your Text. It will changing Open print view in browser.
	}
	return $text;
}
add_filter( 'wcdn_print_view_in_browser_text_in_email', 'change_print_view_in_browser_text_in_email_function', 10, 2 );
```

### **Add Extra Image or logo to recipt invoice**
```
add_action( 'wcdn_after_branding','add_extra_image', 10, 2 );

function add_extra_image() {
	$template_type = wcdn_get_template_type();
	if ($template_type === 'receipt' || $template_type === 'invoice') {
		?>
		<style>
			/* when screen is less than 600px wide show mobile version and hide desktop */
			@media ( max-width: 600px ) {    
		.extra-image-mobile .extra-image {
				display: block;
			}
		.extra-image-mobile {
				position:absolute;
				opacity:1;
				top: 17%;
				left: 40%;
			}	 

		.extra-image .extra-image-desktop {
				display: none;
			}	
		}
		/*when screen is more than 800px wide show desktop version and hide mobile */
		@media ( min-width: 800px ){
		.extra-image-desktop {
			position:absolute;
			opacity:1;
			left: 50%;
			top: 20%;
		}
		.extra-image .extra-image-mobile  {
				display: none;
			}
		}
        /* Print-specific styles, it will modified the PDF */
        @media print {
            .extra-image,
            .extra-image-mobile,
            .extra-image-desktop {
                position: absolute !important; /* Use !important to ensure priority */
                opacity: 1;
                left: 50%;
                top: 5%;
                display: block !important; /* Use !important to ensure priority */
            }
        }
		</style>
			<div class="extra-image">
			<img src="http://print-extra-issue.local/wp-content/uploads/2023/10/beanie-2.jpg" class="extra-image-desktop" width="100" height="100" alt="Stamp">
		</div>
		<?php
	}
}
```

### **​This code will hide your prices in the Delivery Note Template.**
```
/**
 * Add this code snippet in the functions.php file of your currently active theme.
 * ​This code will hide your prices in the Delivery Note Template.
 */
function example_price_free_delivery_note() {
    ?>
        <style>
            .delivery-note .head-item-price,
            .delivery-note .head-price, 
            .delivery-note .product-item-price,
            .delivery-note .product-price,
            .delivery-note .order-items tfoot {
                display: none;
            }
            .delivery-note .head-name,
            .delivery-note .product-name {
                width: 500%;
            }
            .delivery-note .head-quantity,
            .delivery-note .product-quantity {
                width: 500%;
            }
            .delivery-note .order-items tbody tr:last-child {
                border-bottom: 0.24em solid black;
            }
        </style>
    <?php
}
add_action( 'wcdn_head', 'example_price_free_delivery_note', 20 );
```

### **This will hide the billing address for non local-pickup orders.**
```
/**
 * Add this code snippet in the functions.php file of your currently active theme.
 * This will hide the billing address for non local-pickup orders.
 */
function custom_wcdn_address_billing( $formatted_billing_address, $order ) {
    $chosen_methods        = $order->get_shipping_methods();
    $local_pickup_selected = false;
    foreach ( $chosen_methods as $method ) {
        if ( strpos( $method, 'local_pickup' ) !== false ) {
            $local_pickup_selected = true;
            break;
        }
    }
    if ( ! $local_pickup_selected ) {
        $formatted_billing_address = 'N/A';
    }
    return $formatted_billing_address;
}
add_filter( 'wcdn_address_billing', 'custom_wcdn_address_billing', 10, 2 );
```

### **This will add the shipping method in the delivery note when the hide price snippet is applied.**
```
/**
 * Add this code snippet in the functions.php file of your currently active theme.
 * This will add the only localpickup shipping method in the delivery note when the hide price snippet is applied.
 * Use When hiding your prices in the Delivery Note Template snippet is applied.
 */
add_action( 'wcdn_after_items', 'custom_wcdn_after_items_action', 10, 1 );
function custom_wcdn_after_items_action( $order ) {
	if ( wcdn_get_template_type() === 'delivery-note' ) {
		$shipping_methods = $order->get_shipping_methods();
		if ( ! empty( $shipping_methods ) ) {
			foreach ( $shipping_methods as $shipping_method ) {
				if ( isset( $shipping_method['method_id'] ) && 'local_pickup' === $shipping_method['method_id'] ) {
					$shipping_method_title = $shipping_method['name'];

					echo '<table>';
					echo '<tr>';
					echo '<td><strong>Shipping Method:</strong></td>';
					echo '<td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td>';
					echo '<td>' . esc_html( $shipping_method_title ) . '</td>';
					echo '</tr>';
					echo '</table';
					break;
				}
			}
		}
	}
}
```

### **Add special notes in product meta data when Food Store - Online Food Delivery & Pickup plugin is activated.**
```
function add_special_note_meta_field( $fields ) {
    // Check if the specific meta field exists
    if ( isset( $fields['_special_note'] ) ) {
        echo '<ul>';
        echo '<li><strong>Special Note:</strong> ' . esc_html( $fields['_special_note'] ) . '</li>';
        echo '</ul>';
    }
    return $fields;
}
add_filter( 'wcdn_product_meta_data', 'add_special_note_meta_field' );

```

### **Add service type,date & time in the Order info section when Food Store - Online Food Delivery & Pickup plugin is activated.**
```
/**
 * Add this code snippet in functions.php file of your currently active theme.
 * Adding service type,date & time in the Order info section. 
 * Use this snippet only when Food Store - Online Food Delivery & Pickup plugin is activated.
 */
function set_custom_order_fields( $fields, $order ) {
    $new_fields = array();
    
    if( get_post_meta( $order->id, '_wfs_service_type', true ) ) {
        $new_fields['_wfs_service_type'] = array( 
            'label' => 'Service Type:',
            'value' => get_post_meta( $order->id, '_wfs_service_type', true )
        );
    }
    if( get_post_meta( $order->id, '_wfs_service_date', true ) ) {
        $new_fields['_wfs_service_date'] = array( 
            'label' => 'Date:',
            'value' => get_post_meta( $order->id, '_wfs_service_date', true )
        );
    }
    if( get_post_meta( $order->id, '_wfs_service_time', true ) ) {
        $new_fields['_wfs_service_time'] = array( 
            'label' => 'Time:',
            'value' => get_post_meta( $order->id, '_wfs_service_time', true )
        );
    }
    
    return array_merge( $fields, $new_fields );
}
add_filter( 'wcdn_order_info_fields', 'set_custom_order_fields', 10, 2 );
```
### **​This code will hide your prices in all templates.**
```
/**
 * Add this code snippet in the functions.php file of your currently active theme.
 * ​This code will hide your prices in the invoice.
 */
function hide_price_in_all_template() {
    ?>
        <style>
            .order-items .product-price,
            .order-items .total-item-price,
            .order-items .total-quantity,
            .order-items .total-price,
            .order-items .total-name,
            .order-items .head-price,
            .order-items .head-item-price,
            .order-items .product-item-price,
            .order-items .total-item-price,
            .order-items-note .order-items tfoot {
            display:none;
            }
            .order-items .head-name,
            .order-items .product-name {
                width: 100%;
            }
            .order-items .head-quantity,
            .order-items .product-quantity {
                width: 100%;
            }
            .order-items .order-items tbody tr:last-child {
                border-bottom: 0.24em solid black;
            }
        </style>
    <?php
}
add_action( 'wcdn_head', 'hide_price_in_all_template', 20 );
```
### **Print in thermal printer 80mm size.**
```
/**
 * Print in 80mm size.
 */
function print_paper_resize() {
    ?>
<style>
    /* CSS Media Queries for Print
    ------------------------------------------*/
    @media print {
        body {
            font-size: 8.5pt;
            max-width: 80mm;
            margin: auto!important;
            font-weight: 550;
        }
        .shipping-address{
            width:80%!important;
        }
        .billing-address{
            width:70%!important;
            margin-bottom:1em!important;
        }
        h2,h3{
            margin-bottom:0!important;
        }
        th{
            padding-bottom:0!important;
            padding-left:0.5em!important;
        }
        td{
            padding:0.35em 0.35em 0!important;
        }
        .order-addresses{
            margin-bottom:1em!important;
        }
        .order-info li strong {
            font-weight:600!important;
            display:inline!important;
            padding-right:1.4em!important;
        }
        .order-info{
            margin-bottom:0!important;
        }
        .order-branding{
            margin-bottom:0!important;
        }
        .product-quantity, .total-quantity{
            padding-left:1.8em!important;
        }
        .includes_tax {
            white-space:nowrap!important;
        }
        .content {
        /* Remove padding to not generate empty follow up pages */
            padding-bottom: 0;
        }
    }
</style>
    <?php
}
add_action( 'wcdn_head', 'print_paper_resize', 10, 1 );
```
### **Hide Product name and when SKU is set.**
```
function custom_wcdn_order_item_name_filter( $product_name, $item ) {
    // Check if SKU is set for the product
    $product_id = $item['product_id'];
    $product    = wc_get_product( $product_id );
    $sku        = $product->get_sku();
    if ( ! empty( $sku ) ) {
        return '';
    }
    return $product_name;
}
add_filter( 'wcdn_order_item_name', 'custom_wcdn_order_item_name_filter', 10, 2 );
```
### **add fields in to order info section this code is properly working.**
```
function custom_order_info_fields( $fields, $order ) {
    // Add your custom meta fields here
    $custom_fields = array(
        array(
            'label' => 'ID:',
            'value' => $order->get_meta('_billing_tckimlik_vergino', true),
        ),
    );
       
    // Merge the custom fields with the existing fields
    $fields = array_merge( $fields, $custom_fields );
    return $fields;
}
add_filter( 'wcdn_order_info_fields', 'custom_order_info_fields', 10, 2 );
```
### **Modified your Quantity title in print invoice.**
```
/**
 * Add this code snippet in the functions.php file of your currently active theme.
 * Modified your Quantity title in print invoice. any text can be translated using this filter.
 */
function modify_customer_note_title( $translated_text, $text, $domain ) {
	if ( 'woocommerce-delivery-notes' === $domain ) {
		if ( 'Quantity' === $text ) {
			// Replace with your desired title.
			$translated_text = 'Q';
		}
	}
	return $translated_text;
}
add_filter( 'gettext', 'modify_customer_note_title', 20, 3 );
```
### ** Conflict issue with Multi Order for WooCommerce Pro**
```
/**
 * Add this code snippet in the functions.php file of your currently active theme.
 * A blank invoice is printing on suborders in the WooCommerce edit order page, this is conflict issue with  Multi Order for WooCommerce Proa 
 */
function show_or_hide_frontend_suborders_list_view123( $query ) {
    if ( isset( $_GET['action'] ) && 'print_order' == $_GET['action'] ) {
        $query['meta_query'] = array();
    }
    return $query;
}
add_filter( 'woocommerce_order_data_store_cpt_get_orders_query', 'show_or_hide_frontend_suborders_list_view123', 10, 1 );
```

/**
 * Add this code snippet in the functions.php file of your currently active theme.
 * Show print button on based on order status(only work on My-account page).
 */
function custom_show_print_button_for_on_hold( $order_status ) {
	 return ( 'completed' === $order_status ); // Only return true if the order status is 'completed'.
	// return in_array( $order_status, array( 'on-hold', 'completed' ), true ); // Replace order status.
}
add_filter( 'wcdn_show_print_button_for_order_status', 'custom_show_print_button_for_on_hold', 10, 1 );
```



### ** To override template of print invoice in theme**

```
Create following folder in the currently active theme
woocommerce->print-order
Keep all the files of print-order in this folder and make changes as required
Screenshot - https://prnt.sc/RUzhfo2K0e4T
```