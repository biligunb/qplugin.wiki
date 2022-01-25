<?php

/**
 * The plugin bootstrap file
 *
 * This file is read by WordPress to generate the plugin information in the plugin
 * admin area. This file also includes all of the dependencies used by the plugin,
 * registers the activation and deactivation functions, and defines a function
 * that starts the plugin.
 *
 * @link              https://github.com/mongke
 * @since             1.0.0
 * @package           Wc_Qpay_Payment_Gateway
 *
 * @wordpress-plugin
 * Plugin Name:       WooCommerce QPay Payment Gateway
 * Plugin URI:        https://github.com/mongke/wp_qpay_payment_plugin
 * Description:       Qpay payment gateway plugin for WooCoommerce
 * Version:           1.0.0
 * Author:            turuu & bebi
 * Author URI:        https://github.com/mongke
 * License:           GPL-2.0+
 * License URI:       http://www.gnu.org/licenses/gpl-2.0.txt
 * Text Domain:       wc-qpay-payment-gateway
 * Domain Path:       /languages
 */

// If this file is called directly, abort.
if ( ! defined( 'WPINC' ) ) {
	die;
}

/**
 * Currently plugin version.
 * Start at version 1.0.0 and use SemVer - https://semver.org
 * Rename this for your plugin and update it as you release new versions.
 */
define( 'WC_QPAY_PAYMENT_GATEWAY_VERSION', '1.0.0' );

/**
 * The code that runs during plugin activation.
 * This action is documented in includes/class-wc-qpay-payment-gateway-activator.php
 */
function activate_wc_qpay_payment_gateway() {
	require_once plugin_dir_path( __FILE__ ) . 'includes/class-wc-qpay-payment-gateway-activator.php';
	Wc_Qpay_Payment_Gateway_Activator::activate();
}

/**
 * The code that runs during plugin deactivation.
 * This action is documented in includes/class-wc-qpay-payment-gateway-deactivator.php
 */
function deactivate_wc_qpay_payment_gateway() {
	require_once plugin_dir_path( __FILE__ ) . 'includes/class-wc-qpay-payment-gateway-deactivator.php';
	Wc_Qpay_Payment_Gateway_Deactivator::deactivate();
}

register_activation_hook( __FILE__, 'activate_wc_qpay_payment_gateway' );
register_deactivation_hook( __FILE__, 'deactivate_wc_qpay_payment_gateway' );

/**
 * The core plugin class that is used to define internationalization,
 * admin-specific hooks, and public-facing site hooks.
 */
require plugin_dir_path( __FILE__ ) . 'includes/class-wc-qpay-payment-gateway.php';

/**
 * WooCommerce missing notice.
 */
function woocommerce_missing_notice() {
  include plugin_dir_path(__FILE__) . 'includes/html-notice-missing-woocommerce.php';
}

/**
 * 
 * qpay gateway init
 */
function qpay_init_gateway_class() {
  if(class_exists('WC_Payment_Gateway')) {
    class WC_Qpay_Gateway extends WC_Payment_Gateway {
      /*
      * Class constructor
      */
      public function __construct() {
        $this->id = 'qpay';                                               // payment gateway plugin ID
        // URL of the icon that will be displayed on checkout page near your gateway name
        $this->icon = plugin_dir_url( __FILE__ ) . 'assets/images/icons/logo_100px.png';
        $this->has_fields = true;                                             // in case you need a custom credit card form
        $this->method_title = 'Qpay Gateway';
        $this->method_description = 'Qpay payment posibility'; // will be displayed on the options page

        // gateways can support subscriptions, refunds, saved payment methods,
        // but in this tutorial we begin with simple payments
        $this->supports = array('products');
      
        // Method with all the options fields
        $this->init_form_fields();
      
        // Load the settings.
        $this->init_settings();
        $this->title = $this->get_option( 'title' );
        $this->description = $this->get_option( 'description' );
        $this->type = $this->get_option( 'type' );
        $this->default_status = apply_filters( 'qpay_process_payment_order_status', 'pending' );
        $this->enabled = $this->get_option( 'enabled' );
        $this->testmode = 'yes' === $this->get_option( 'testmode' );
        $this->invoice_code = $this->get_option( 'invoice_code' );
        $this->verification_code = $this->testmode ? $this->get_option( 'test_verification_code' ) : $this->get_option( 'verification_code' );
        $this->merchant_code = $this->testmode ? $this->get_option( 'test_merchant_code' ) : $this->get_option( 'merchant_code' );
        $this->customer_code = $this->testmode ? $this->get_option( 'test_customer_code' ) : $this->get_option( 'customer_code' );
        $this->auth_basic_token = $this->testmode ? $this->get_option( 'test_auth_basic_token' ) : $this->get_option( 'auth_basic_token' );
        $this->invoice_description = 'Sukhee test';
        $this->item_btuk_code = "8821"; // TODO:taxonomy id or order id?
        $this->vat_flag = "1"; // TODO: vat enable or not in settings?
        $this->merchant_branch_code = "1";
        $this->pos_id = "1";
        $this->merchant_invoice_number_prefix = "qpay_wc_plugin_invoice_id_";

        // This action hook saves the settings
        add_action( 'woocommerce_update_options_payment_gateways_' . $this->id, array( $this, 'process_admin_options' ) );
      
        // We need custom JavaScript to obtain a token
        add_action( 'wp_enqueue_scripts', array( $this, 'payment_scripts' ) );

        // thank you page output
        add_action( 'woocommerce_receipt_'.$this->id, array( $this, 'generate_qr_code' ), 4, 1 );
      
        // You can also register a webhook here
        // add_action( 'woocommerce_qpay_webhook', array( $this, 'webhook' ) );

        // Thank you page customization
        add_action( 'woocommerce_thankyou', array( $this, 'qpay_add_content_thankyou' ), 5);
        
        // Payment listener/API hook
        // add_action('woocommerce_api_wc_qpay_gateway', array($this, 'process_callback'));
        // add_action('woocommerce_api_wc_valitor_gateway', array($this, 'process_callback'));
      }

      /*
      * Plugin options, we deal with it in Step 3 too
      */
      public function init_form_fields() {
        $this->form_fields = array(
          'enabled' => array(
            'title'       => 'Enable/Disable',
            'label'       => 'Enable Qpay Gateway',
            'type'        => 'checkbox',
            'description' => '',
            'default'     => 'no'
          ),
          'title' => array(
            'title'       => 'Title',
            'type'        => 'text',
            'description' => 'This controls the title which the user sees during checkout.',
            'default'     => 'Qpay payment',
            'desc_tip'    => true
          ),
          'description' => array(
            'title'       => 'Description',
            'type'        => 'textarea',
            'description' => 'This controls the description which the user sees during checkout.',
            'default'     => 'Pay with your order via Qpay payment gateway.'
          ),
          'type' => array(
            'title'       => 'Type',
            'type'        => 'text',
            'default'     => 4
          ),
          'testmode' => array(
            'title'       => 'Test mode',
            'label'       => 'Enable Test Mode',
            'type'        => 'checkbox',
            'description' => 'Place the payment gateway in test mode using test Authentication keys.',
            'default'     => 'yes',
            'desc_tip'    => true
          ),
          'invoice_code' => array(
            'title'       => 'Invoice code',
            'type'        => 'text',
            'default'     => 'BEELOG_MN_INVOICE'
          ),
          'test_auth_basic_token' => array(
            'title'       => 'Test auth basic token',
            'type'        => 'text',
            'default'     => 'cXBheV9iZWVsb2dfbW46RmhuM1I2aFU'
          ),
          'test_merchant_code' => array(
            'title'       => 'Test merchant code',
            'type'        => 'text',
            'default'     => 'BEELOG_MN'
          ),
          'test_verification_code' => array(
            'title'       => 'Test verification code',
            'type'        => 'text',
            'default'     => 'pNpnrkyX3aB37yU3'
          ),
          'test_customer_code' => array(
            'title'       => 'Test customer code',
            'type'        => 'text',
            'default'     => '84032614'
          ),
          'auth_basic_token' => array(
            'title'       => 'Live auth basic token',
            'type'        => 'text'
          ),
          'merchant_code' => array(
            'title'       => 'Live merchant code',
            'type'        => 'text'
          ),
          'verification_code' => array(
            'title'       => 'Live verification code',
            'type'        => 'text'
          ),
          'customer_code' => array(
            'title'       => 'Live customer code',
            'type'        => 'text'
          )
        );
      }

        /*
      * You will need it if you want your custom credit card form, Step 4 is about it
      */
      public function payment_fields() {
        // ok, let's display some description before the payment form
        if ( $this->description ) {
          // you can instructions for test mode, I mean test card numbers etc.
          if ( $this->testmode ) {
            $this->description .= ' TEST MODE ENABLED. In test mode, you can use test customer settings <a href="https://qpay.mn/#faqs" target="_blank" rel="noopener noreferrer">documentation</a>.';
            $this->description  = trim( $this->description );
          }

          // display the description with <p> tags etc.
          echo wpautop( wp_kses_post( $this->description ) );
        }
      }

      /*
      * Custom CSS and JS, in most cases required only when you decided to go with a custom credit card form
      */
      public function payment_scripts() {
        // we need JavaScript to process a token only on cart/checkout pages, right?
        if ( ! is_cart() && ! is_checkout() && ! isset( $_GET['pay_for_order'] ) ) {
          return;
        }

        // if our payment gateway is disabled, we do not have to enqueue JS too
        if ( 'no' === $this->enabled ) {
          return;
        }

        // no reason to continue if followings are not set
        if ( empty( $this->type ) || empty( $this->verification_code ) || empty( $this->merchant_code ) || empty( $this->customer_code ) || empty( $this->auth_basic_token )) {
          return;
        }

        // do not work with card details without SSL unless your website is in a test mode
        // if ( ! $this->testmode && ! is_ssl() ) {
        //   return;
        // }

        $ver = WC_QPAY_PAYMENT_GATEWAY_VERSION;

        if ( is_checkout() ) {
			    wp_enqueue_style( 'qpay-selectize', plugins_url( 'assets/css/selectize.min.css' , __FILE__ ), array(), '0.12.6' );
				  wp_enqueue_script( 'qpay-selectize', plugins_url( 'assets/js/selectize.min.js' , __FILE__ ), array( 'jquery' ), '0.12.6', false );
			  }
		
        wp_register_style( 'qpay-jquery-confirm', plugins_url( 'assets/css/jquery-confirm.min.css' , __FILE__ ), array(), '3.3.4' );
        wp_register_style( 'qpay-qr-code', plugins_url( 'assets/css/qpay.css' , __FILE__ ), array( 'qpay-jquery-confirm' ), $ver );
        
        wp_register_script( 'qpay-qr-code', plugins_url( 'assets/js/easy.qrcode.min.js' , __FILE__ ), array( 'jquery' ), '3.6.0', true );
        wp_register_script( 'qpay-jquery-confirm', plugins_url( 'assets/js/jquery-confirm.min.js' , __FILE__ ), array( 'jquery' ), '3.3.4', true );
        wp_register_script( 'qpay', plugins_url( 'assets/js/qpay.js' , __FILE__ ), array( 'jquery', 'qpay-qr-code', 'qpay-jquery-confirm' ), $ver, true );
      }

      /*
      * Fields validation, more in Step 5
      */
      public function validate_fields() {
        if( empty($_POST['billing_first_name'])) {
          wc_add_notice('First name is required!', 'error');
          return false;
        }

        // no reason to continue if followings are not set
        if ( empty( $this->type ) || empty( $this->verification_code ) || empty( $this->merchant_code ) || empty( $this->customer_code ) || empty( $this->auth_basic_token )) {
          wc_add_notice('Please check the Qpay settings', 'error');
          return false;
        }

        return true;
      }

      /*
      * We're processing the payments here, everything about it is in Step 5
      */
      public function process_payment($order_id) {
        // wc_add_notice('in process payment', 'notice');
        global $woocommerce;

        // we need it to get any order detailes
        $order = wc_get_order($order_id);
        // Mark as pending (we're awaiting the payment)
        $order->update_status( $this->default_status );

        // update meta
        // update_post_meta( $order->get_id(), '_qpay_order_paid', 'no' );

        /*
        * Array with parameters for API interaction
        */
        // $args = array();

        /*
        * Your API interaction could be built with wp_remote_post()
        */
        define( 'WP_DEBUG', true );

        $invoice_date = get_the_date( 'Y-m-d H:i:s' ) . '.00'; // "2019-11-29 09:11:03.840" https://wordpress.org/support/article/formatting-date-and-time/

        $array_with_parameters->type = $this->type;
        $array_with_parameters->merchant_code = $this->merchant_code;
        $array_with_parameters->merchant_verification_code = $this->verification_code;
        $array_with_parameters->merchant_customer_code = $this->customer_code;
        $array_with_parameters->json_data->invoice_code = $this->invoice_code;
        $array_with_parameters->json_data->merchant_branch_code = $this->merchant_branch_code;
        $array_with_parameters->json_data->pos_id = $this->pos_id;
        $array_with_parameters->json_data->merchant_invoice_number = $this->merchant_invoice_number_prefix . $order_id;
        $array_with_parameters->json_data->invoice_date = $invoice_date; 
        $array_with_parameters->json_data->invoice_description = $this->invoice_description;
        $array_with_parameters->json_data->invoice_total_amount = $order->get_total();
        $array_with_parameters->json_data->item_btuk_code = $this->item_btuk_code; // TODO:taxonomy id?
        $array_with_parameters->json_data->vat_flag = $this->vat_flag; // TODO: vat enable or not in settings?

        $args = array(
          'headers'     => array('Content-Type' => 'application/json', 'Authorization' => 'Basic ' . $this->auth_basic_token ),
          'body'        => json_encode($array_with_parameters),
          'method'      => 'POST',
          'data_format' => 'body',
        );
        // wc_add_notice('posting payment', 'notice');
        // wc_add_notice(json_encode($args, true), 'notice');
        $response = wp_remote_post($this->get_payment_url(), $args);
        // wc_add_notice($response, 'error');
        // wc_add_notice('after payment', 'notice');
        // wc_add_notice($response, 'notice');
        // wc_add_notice(json_encode($args, true), 'notice');

        if(!is_wp_error($response)) {
        // if(true) {
          // wc_add_notice($response['body'], 'notice');
          // wc_add_notice('no error payment', 'notice');
          // $this->generate_qr_code($order->get_id());
          
          $body = json_decode($response['body'], true);
          // TODO: remove after demo
          // $body = json_decode("{\"type\":\"4\",\"result_code\":\"0\",\"result_msg\":\"SUCCESS\",\"json_data\":{\"invoice_id\":\"200000034912289\",\"qPay_QRcode\":\"7729010270258857665926772854466604\",\"qPay_QRimage\":\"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\",\"qPay_url\":\"http://qpay.mn/q/?q=7729010270258857665926772854466604\",\"qPay_shortUrl\":\"https://s.qpay.mn/R0GlvHanNp\",\"qPay_deeplink\":[{\"name\":\"Khan bank\",\"description\":\"Хаан банк\",\"logo\":\"https://qpay.mn/q/logo/khanbank.png\",\"link\":\"khanbank://q?qPay_QRcode=7729010270258857665926772854466604\"},{\"name\":\"State bank\",\"description\":\"Төрийн банк\",\"logo\":\"https://qpay.mn/q/logo/statebank.png\",\"link\":\"statebank://q?qPay_QRcode=7729010270258857665926772854466604\"},{\"name\":\"Xac bank\",\"description\":\"Хас банк\",\"logo\":\"https://qpay.mn/q/logo/xacbank.png\",\"link\":\"xacbank://q?qPay_QRcode=7729010270258857665926772854466604\"},{\"name\":\"Trade and Development bank\",\"description\":\"TDB online\",\"logo\":\"https://qpay.mn/q/logo/tdbbank.png\",\"link\":\"tdbbank://q?qPay_QRcode=7729010270258857665926772854466604\"},{\"name\":\"Most money\",\"description\":\"МОСТ мони\",\"logo\":\"https://qpay.mn/q/logo/most.png\",\"link\":\"most://q?qPay_QRcode=7729010270258857665926772854466604\"},{\"name\":\"National investment bank\",\"description\":\"Үндэсний хөрөнгө оруулалтын банк\",\"logo\":\"https://qpay.mn/q/logo/nibank.png\",\"link\":\"nibank://q?qPay_QRcode=7729010270258857665926772854466604\"},{\"name\":\"Chinggis khaan bank\",\"description\":\"Чингис Хаан банк\",\"logo\":\"https://qpay.mn/q/logo/ckbank.png\",\"link\":\"ckbank://q?qPay_QRcode=7729010270258857665926772854466604\"},{\"name\":\"Capitron bank\",\"description\":\"Капитрон банк\",\"logo\":\"https://qpay.mn/q/logo/capitronbank.png\",\"link\":\"capitronbank://q?qPay_QRcode=7729010270258857665926772854466604\"},{\"name\":\"Bogd bank\",\"description\":\"Богд банк\",\"logo\":\"https://qpay.mn/q/logo/bogdbank.png\",\"link\":\"bogdbank://q?qPay_QRcode=7729010270258857665926772854466604\"}]}}", true);
            // it could be different depending on your payment processor
          // wc_add_notice($body['result_msg'], 'notice');
            
          if ($body['result_msg'] == 'SUCCESS') {
            // $qpay_code = $body->json_data->qPay_QRcode;
            // we received the payment
            // $order->payment_complete();
            // $order->reduce_order_stock();
            // wc_add_notice('no error result_msg', 'notice');
            $json_data = json_encode($body['json_data'], true);
            // wc_add_notice($json_data, 'notice');
            // wc_add_notice('no error json_data', 'notice');
            // some notes to customer (replace true with false to make it private)
            $order->add_order_note('Hey, your orders Qpay! Thank you!', true);

            // Empty cart
            // $woocommerce->cart->empty_cart();

            // $body['qPay_QRcode'];
            // $content = $json_data->qPay_QRcode;
            $json_data = json_decode($json_data, true);
            $content = $json_data['qPay_QRcode'];
            // wc_add_notice($content, 'notice');

            $deep_link = $this->qpay_qr_code_create( $content, $json_data['qPay_url']);
            // wc_add_notice($deep_link, 'notice');

            $order->add_order_note($deep_link, true);
            // do_action('woocommerce_qpay_webhook');

            $redirect_url = add_query_arg( array(
              'qpay_code' => $content,
            ), $order->get_checkout_payment_url( true ) );

            update_post_meta( $order_id, '_invoice_date', $invoice_date);

            // Redirect to the thank you page
            // return array(
            //   'result' => 'success',
            //   'redirect' => $redirect_url
            // );
            return array(
              'result' => 'success',
              'redirect' => apply_filters( 'qpay_process_payment_redirect', $redirect_url, $order )
            );

          } else {
            wc_add_notice('Please try again.', 'error');
            wc_add_notice($body['result_msg'], 'error');
            return;
          }
        } else {
          wc_add_notice('Connection error.', 'error');
          return;
        }
      }

    /**
     * Show Qpay details as html output
     *
     * @param WC_Order $order_id Order id.
     * @return string
     */
    public function generate_qr_code( $order_id ) {
      // get order object from id
      $order = wc_get_order( $order_id );
      $total = apply_filters( 'qpay_order_total_amount', $order->get_total(), $order );

      // for users not logged in
      add_action('wp_ajax_nopriv_get_invoice_status', 'get_invoice_status' );

      // for users logged in
      add_action('wp_ajax_get_invoice_status', 'get_invoice_status');

      // enqueue required css & js files
      wp_enqueue_style( 'qpay-jquery-confirm' );
      wp_enqueue_style( 'qpay-qr-code' );
      wp_enqueue_script( 'qpay-jquery-confirm' );
      wp_enqueue_script( 'qpay-qr-code' );
      wp_enqueue_script( 'qpay' );

      // add localize scripts
      wp_localize_script( 'qpay', 'qpay_params',
                array( 
          'ajaxurl'           => admin_url( 'admin-ajax.php' ),
          'orderid'           => $order_id,
          'order_key'         => $order->get_order_key(),
          'transaction_text'  => apply_filters( 'qpay_transaction_id_text', __( 'QR payment successful:', 'wc-qpay-payment-gateway' ) ),
          'processing_text'   => apply_filters( 'qpay_payment_processing_text', __( 'Please wait while we are processing your request...', 'wc-qpay-payment-gateway' ) ),
          'callback_url'      => $this->get_return_url($order),
          'payment_url'       => $order->get_checkout_payment_url(),
          'cancel_url'        => apply_filters( 'qpay_payment_cancel_url', wc_get_checkout_url(), $this->get_return_url( $order ), $order ),
          'intent_interval'   => apply_filters( 'qpay_auto_open_interval', 1000 ),
          'app_version'       => WC_QPAY_PAYMENT_GATEWAY_VERSION,
                )
      );

          /**
       * Get the invoice status.
       *
       * @param  string $order_id Order ID.
       *
       * @return string.
       */
      function get_invoice_status() {
        echo 'hello';
        $order_id = $_POST['order_id'];
        echo $order_id;
        // // $invoice_date = get_post_meta( $order_id, '_invoice_date', true );
        // // echo $invoice_date;
        // $order = wc_get_order($order_id);
        // // echo $order;
        // // echo $this->merchant_code;
        // $type = '1';
        // $lang = 'MON';
        // $array_with_parameters = new \stdClass(); 
        // $array_with_parameters->type = $type;
        // $array_with_parameters->merchant_code = $this->merchant_code;
        // $array_with_parameters->merchant_verification_code = $this->verification_code;
        // $array_with_parameters->json_data = new \stdClass(); 
        // $array_with_parameters->json_data->lang_code = $lang;
        // $array_with_parameters->json_data->invoice_code = $this->invoice_code;
        // $array_with_parameters->json_data->merchant_branch_code = $this->merchant_branch_code;
        // $array_with_parameters->json_data->merchant_invoice_number = $this->merchant_invoice_number_prefix . $order_id;

        // $args = array(
        //   'headers'     => array('Content-Type' => 'application/json', 'Authorization' => 'Basic ' . $this->auth_basic_token ),
        //   'body'        => json_encode($array_with_parameters),
        //   'method'      => 'POST',
        //   'data_format' => 'body',
        // );
        // echo 'checking status ...';
        // // wc_add_notice(json_encode($args, true), 'notice');
        // $response = wp_remote_post($this->get_status_url(), $args);
        // $resp = json_encode($response, true);
        // echo $resp;
        die();
        // return $response;
      }
      // add html output on payment endpoint
      if( 'yes' === $this->enabled && $order->needs_payment() === true && $order->has_status( $this->default_status ) ) { ?>
          <section class="woo-qpay-section">
            <div class="qpay-info">
              <h6 class="qpay-waiting-text">
                <?php _e( 'Please wait and don\'t press back or refresh this page while we are processing your payment.', 'qpay-qr-code-payment-for-woocommerce' ); ?>
              </h6>
              <button id="qpay-processing" class="btn button" disabled="disabled"><?php _e( 'Waiting for payment...', 'wc-qpay-payment-gateway' ); ?></button>
            </div>

            <?php do_action( 'qpay_after_before_title', $order ); ?>
            <div class="qpay-buttons" style="display: none;">
              <button id="qpay-confirm-payment" class="btn button"><?php _e( 'QR generate', 'wc-qpay-payment-gateway' ); ?></button>
              <?php if ( apply_filters( 'qpay_show_cancel_button', true ) ) { ?>
                <button id="qpay-cancel-payment" class="btn button"><?php _e( 'Cancel', 'wc-qpay-payment-gateway' ); ?></button>
              <?php } ?>
            </div>
            <?php if ( apply_filters( 'qpay_show_choose_payment_method', true ) ) { ?>
              <div style="margin-top: 5px;">
                <span class="qpay-return-link"><?php _e( 'Choose another payment method', 'wc-qpay-payment-gateway' ); ?></span>
              </div>
            <?php } ?>

            <?php do_action( 'qpay_after_payment_buttons', $order ); ?>
            <div id="js_qrcode">
              <div id="qpay-qrcode"<?php echo isset( $style ) ? $style : ''; ?>>
                <?php do_action( 'qpay_after_qr_code', $order ); ?>
              </div>

              <?php if ( apply_filters( 'qpay_show_order_total', true ) ) { ?>
                <div id="qpay-order-total" class="qpay-order-total">
                  <?php _e( 'Amount to be Paid:', 'wc-qpay-payment-gateway' ); ?> 
                  <span id="qpay-order-total-amount-<?php echo $this->app_theme; ?>">₮<?php echo $total; ?></span>
                </div>
              <?php } ?>

              <?php if ( apply_filters( 'qpay_show_description', true ) ) { ?>
                <div id="qpay-description" class="qpay-description">
                </div>
              <?php } ?>
              <!-- <input type="hidden" id="data-qr-code" data-width="180" data-height="180" data-link="https://qpay.mn/q/?q=<?php echo $qpay_code = $_GET['qpay_code'] ?>&pn=<?php echo preg_replace('/[^\p{L}\p{N}\s]/u', '', $this->name ); ?>&am=<?php echo $total; ?>&tr=<?php echo $order->get_id(); ?>&tn=<?php _e( 'ORDER ID', 'wc-qpay-payment-gateway' ); ?> <?php echo htmlentities( $order->get_order_number() ); ?>&mc=0000&mode=00"> -->
              <input type="hidden" id="data-qr-code" data-width="180" data-height="180" data-link="<?php echo $qpay_code = $_GET['qpay_code'] ?>">
              <input type="hidden" id="data-dialog-box" data-pay="60%" data-confirm="50%" data-redirect="40%" data-offset="40">
            </div>

            <div id="payment-success-container" style="display: none;"></div>
            
          </div>
        </section>
        <?php 

        $this->print_invoice_status_check_info($order_id);
      }
    }

      public function qpay_qr_code_create($qpay_code, $url = 'https://qpay.mn/q/?q='){
        $size = 200;
        $url = $url . $qpay_code;
        $image = 'https://chart.googleapis.com/chart?chs=' . $size . 'x' . $size . '&cht=qr&chld=H|1&chl=' . $qpay_code;
        $alt = "qpay QR code";
        //https://qpay.mn/q/?q=7729010270258857665926772854466604
        $output = '<img id="qr_code_qpay" src="' . $image . '" alt="' . $alt . '" width="' . $size . '" height="' . $size . '" />';
        $deep_link = '<a href="'. $url .'">' . $output . '</a>';
        
        return $deep_link;
      }

      public function qpay_add_content_thankyou($order_id) {
        $order = wc_get_order($order_id);
        $qpay_code = $_GET['qpay_code'];

        $deep_link = $this->qpay_qr_code_create($qpay_code);
        if ($qpay_code){
            echo $order->get_billing_first_name(). " here is you can pay your order via Qpay QR code:\n<div>" . $deep_link . "</div>"; 

            // $this->get_invoice_status($order_id);
        }
      }

      /**
       * Get the invoice status.
       *
       * @param  string $order_id Order ID.
       *
       * @return string.
       */
      public function print_invoice_status_check_info($order_id) {
        $invoice_date = get_post_meta( $order_id, '_invoice_date', true );
        // echo $invoice_date;
        $order = wc_get_order($order_id);
        // echo $order;
        // echo $this->merchant_code;
        $type = '1';
        $lang = 'MON';
        $array_with_parameters = new \stdClass(); 
        $array_with_parameters->type = $type;
        $array_with_parameters->merchant_code = $this->merchant_code;
        $array_with_parameters->merchant_verification_code = $this->verification_code;
        $array_with_parameters->json_data = new \stdClass(); 
        $array_with_parameters->json_data->lang_code = $lang;
        $array_with_parameters->json_data->invoice_code = $this->invoice_code;
        $array_with_parameters->json_data->merchant_branch_code = $this->merchant_branch_code;
        $array_with_parameters->json_data->merchant_invoice_number = $this->merchant_invoice_number_prefix . $order_id;

        $args = array(
          'headers'     => array('Content-Type' => 'application/json', 'Authorization' => 'Basic ' . $this->auth_basic_token ),
          'body'        => json_encode($array_with_parameters),
          'method'      => 'POST',
          'data_format' => 'body',
        );
        // $response = wp_remote_post($this->get_status_url(), $args);

        // echo json_encode($response, true);
        $resp = new \stdClass();
        $resp->url = $this->get_status_url();
        $resp->args = $args;
        $resp = json_encode($resp, true);
        echo $resp;
      }

      public function my_action2($order_id) {
        $invoice_date = get_post_meta( $order_id, '_invoice_date', true );
        // echo $invoice_date;
        $order = wc_get_order($order_id);
        // echo $order;
        // echo $this->merchant_code;
        $type = '1';
        $lang = 'MON';
        $array_with_parameters = new \stdClass(); 
        $array_with_parameters->type = $type;
        $array_with_parameters->merchant_code = $this->merchant_code;
        $array_with_parameters->merchant_verification_code = $this->verification_code;
        $array_with_parameters->json_data = new \stdClass(); 
        $array_with_parameters->json_data->lang_code = $lang;
        $array_with_parameters->json_data->invoice_code = $this->invoice_code;
        $array_with_parameters->json_data->merchant_branch_code = $this->merchant_branch_code;
        $array_with_parameters->json_data->merchant_invoice_number = $this->merchant_invoice_number_prefix . $order_id;
      
        $args = array(
          'headers'     => array('Content-Type' => 'application/json', 'Authorization' => 'Basic ' . $this->auth_basic_token ),
          'body'        => json_encode($array_with_parameters),
          'method'      => 'POST',
          'data_format' => 'body',
        );
        // $response = wp_remote_post($this->get_status_url(), $args);
      
        // echo json_encode($response, true);
        $resp = new \stdClass();
        $resp->url = $this->get_status_url();
        $resp->args = $args;
        $resp = json_encode($resp, true);
        echo $resp;

        return 12;
      }

      /**
       * Get the status URL.
       *
       * @param none
       *
       * @return string.
       */
      protected function get_status_url() {
        return 'http://43.231.112.201:8080/WebServiceQPayMerchant.asmx/qPay_checkInvoicePayment2';
      }
 
      /**
       * Get the payment URL.
       *
       * @return string.
       */
      protected function get_payment_url() {
        return 'http://43.231.112.201:8080/WebServiceQPayMerchant.asmx/qPay_genInvoiceSimple';
      }

      /*
      * In case you need a webhook, like Qpay, PayPal IPN etc
      */
      public function webhook() {
        $order = wc_get_order($_GET['id']);
        $order->payment_complete();
        $order->reduce_order_stock();

        update_option('webhook_debug', $_GET);
      }
    }
  } else {
    add_action('admin_notices', 'woocommerce_missing_notice');
  }
}

function my_action() {
  global $wpdb; // this is how you get access to the database

  $whatever = intval( $_POST['whatever'] );

  $whatever += 10;

        echo $whatever;
        return 3;

  wp_die(); // this is required to terminate immediately and return a proper response
}


/**
 * Begins execution of the plugin.
 *
 * Since everything within the plugin is registered via hooks,
 * then kicking off the plugin from this point in the file does
 * not affect the page life cycle.
 *
 * @since    1.0.0
 */
function run_wc_qpay_payment_gateway() {

	$plugin = new Wc_Qpay_Payment_Gateway();
  $plugin->run();
  
  /*
   * The class itself, please note that it is inside plugins_loaded action hook
   */
  add_action( 'plugins_loaded','qpay_init_gateway_class' );
  // for users not logged in
  add_action('wp_ajax_nopriv_get_invoice_status', array( 'WC_Payment_Gateway',  'get_invoice_status' ));

  // for users logged in
  add_action('wp_ajax_get_invoice_status', array( 'WC_Payment_Gateway',  'get_invoice_status' ));

  add_action('wp_ajax_nopriv_get_status_url', 'get_status_url');
  
  add_action( 'wp_ajax_my_action', 'my_action' );
  add_action( 'wp_ajax_my_action2', 'my_action2' );

  // add_action( 'wp_ajax_example_ajax_request', 'example_ajax_request' );
  // add_action( 'wp_ajax_nopriv_example_ajax_request','example_ajax_request' );
  // wp_enqueue_script( 'test', plugins_url( 'assets/js/qpay.js', __FILE__ ), array('jquery'), '1.0', true );
  // wp_localize_script( 'test', 'qpay_params', array( 'ajax_url' => admin_url( 'admin-ajax.php') , 'order_id' => 711 ) );
  
  // function example_ajax_request() {
  //     echo"d";
  //     die();
  // }

}
run_wc_qpay_payment_gateway();
