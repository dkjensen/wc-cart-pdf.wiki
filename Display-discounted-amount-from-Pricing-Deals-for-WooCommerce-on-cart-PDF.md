1. Copy the plugin file `templates/cart-table.php` to your child theme folder `woocommerce/wc-cart-pdf/cart-table.php`
2. Replace [these lines](https://github.com/dkjensen/wc-cart-pdf/blob/e5f6b8ae2cd5acfb7bbc780670412623b8567085/templates/cart-table.php#L104-L107) with the following and save

        <?php
        /**
         * Show discounted subtotal from pricing deals plugin
         */
        global $vtprd_cart;

        if( is_object( $vtprd_cart ) && $vtprd_cart->yousave_cart_total_amt > 0 ) :
        ?>

        <tr class="cart-subtotal">
			<th class="row-subtotal" colspan="4" style="text-align: right;"><?php _e( 'Subtotal', 'woocommerce' ); ?></th>
			<td class="row-subtotal" data-title="<?php esc_attr_e( 'Subtotal', 'woocommerce' ); ?>"><?php print wc_price( WC()->cart->get_subtotal() + $vtprd_cart->yousave_cart_total_amt ); ?></td>
        </tr>

        <tr class="cart-subtotal">
			<th class="row-subtotal" colspan="4" style="text-align: right;"><?php _e( 'Discounted amount', 'woocommerce' ); ?></th>
			<td class="row-subtotal" data-title="<?php esc_attr_e( 'Discounted amount', 'woocommerce' ); ?>"><?php print wc_price( $vtprd_cart->yousave_cart_total_amt ); ?></td>
        </tr>

        <?php else : ?>

        <tr class="cart-subtotal">
			<th class="row-subtotal" colspan="4" style="text-align: right;"><?php _e( 'Subtotal', 'woocommerce' ); ?></th>
			<td class="row-subtotal" data-title="<?php esc_attr_e( 'Subtotal', 'woocommerce' ); ?>"><?php wc_cart_totals_subtotal_html(); ?></td>
        </tr>

        <?php endif; ?>

This will produce the cart PDF subtotals box to display like the following

![](https://seattlewebco.com/wp-content/uploads/2019/03/screenshot-3.png)
