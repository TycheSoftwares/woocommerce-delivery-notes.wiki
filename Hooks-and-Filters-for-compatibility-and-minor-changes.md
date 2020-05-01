# Hooks and Filters

### **This will quickly change the font of the invoice and delivery note.**

```
/**
 * Add this code snippet in functions.php file of your currently active theme.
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
 * Add this code snippet in functions.php file of your currently active theme.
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
 * Add this code snippet in functions.php file of your currently active theme.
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