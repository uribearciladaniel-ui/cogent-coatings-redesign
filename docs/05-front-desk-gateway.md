# 5. "Front Desk" Payment Method

**Tools:** PHP, WooCommerce Payment Gateway API

- Custom WooCommerce gateway (`WC_Cogent_Front_Desk_Gateway`) for orders the customer already paid in person (bank transfer or card terminal). It records the order as paid without any online charge.
- **Visible only to administrators and shop managers.** Customers never see it at checkout.
- The order button changes to "Confirm Payment" when this method is selected.
- **Technical detail:** the gateway is registered on the `woocommerce_payment_gateways` filter rather than on `plugins_loaded`, because themes load after that hook has already fired.
