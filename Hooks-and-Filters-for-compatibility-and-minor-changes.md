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