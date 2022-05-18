<span class="toc-anchor anchor-level-1" id="gls-shipping-for-magento-2"></span>
# GLS Shipping for Magento 2

Plugin provider: **GLS Germany GmbH & Co. OHG**

<div class="toc">
<ul>
<li>
<a href="#subject">Subject</a>
</li>
<li>
<a href="#installation">Installation</a>
</li>
<li>
<a href="#requirements-for-operation">Requirements for Operation</a>
</li>
<li>
<a href="#scenarios">Scenarios</a>
<ul>
<li>
<a href="#how-to-check-out-with-gls-shipping">How to check out with GLS Shipping</a>
<ul>
<li>
<a href="#store-configuration">Store Configuration</a>
</li>
<li>
<a href="#rates-configuration">Rates Configuration</a>
</li>
<li>
<a href="#module-configuration">Module Configuration</a>
</ul>
</li>
<li>
<a href="#how-to-use-cash-on-delivery">How to Use Cash on Delivery</a>
</li>
<li>
<a href="#how-to-create-a-domestic-shipping-label">How to Create a Domestic Shipping Label</a>
</li>
<li>
<a href="#how-to-create-international-shipping-labels">How to Create International Shipping Labels</a>
</li>
<li>
<a href="#how-to-access-shipping-labels">How to Access Shipping Labels</a>
</li>
<li>
<a href="#how-to-offer-value-added-services-to-recipients">How to Offer Value-added Services to Recipients</a>
</li>
<li>
<a href="#how-to-book-value-added-services-as-merchant">How to Book Value-added Services as Merchant</a>
</li>
<li>
<a href="#how-to-track-a-shipment">How to Track a Shipment</a>
</li>
<li>
<a href="#how-to-batch-process-shipments-%28mass-action%29">How to Batch Process Shipments (Mass Action)</a>
</li>
<li>
<a href="#how-to-cancel-a-shipment">How to Cancel a Shipment</a>
</li>
<li>
<a href="#how-to-review-order-fulfillment-status">How to Review Order Fulfillment Status</a>
</ul>
</li>
<li>
<a href="#data-privacy">Data privacy</a>
</li>
<li>
<a href="#troubleshooting">Troubleshooting</a>
<ul>
<li>
<a href="#review-response-messages">Review response messages</a>
</li>
<li>
<a href="#review-log-files">Review Log Files</a>
</li>
<li>
<a href="#resolve-errors">Resolve Errors</a>
</ul>
</li>
<li>
<a href="#uninstallation">Uninstallation</a>
</li>
<li>
<a href="#technical-support">Technical Support</a>
</li>
</ul>
</div>

<span class="toc-anchor anchor-level-2" id="subject"></span>
## Subject

The official plugin _GLS Shipping_ for Magento 2 allows to offer GLS as delivery method together with optional shipping services in checkout. GLS shipping labels can subsequently be created and printed directly from the Magento admin panel. The extension integrates the GLS WebAPI for parcel processing and cancellation into the order processing workflow of Magento.

Please note that _GLS Shipping_ is a plugin for customers of **GLS Germany GmbH & Co OHG**.

<span class="toc-anchor anchor-level-2" id="installation"></span>
## Installation

The extension _GLS Shipping_ for Magento 2 consists of multiple packages. As an integrator, you acquire the Composer package `gls/shipping-m2` from the [Magento Marketplace](https://marketplace.magento.com/gls-shipping-m2.html). Further packages will be installed as dependencies. Proceed with the [installation via Magento Extension Manager](https://docs.magento.com/marketplace/user_guide/buyers/install-extension.html) or follow the [command line installation procedure](https://devdocs.magento.com/extensions/install/).

The installation steps can also be found in the `README.md` file included with the module.

It is advised to install the additional package [`netresearch/module-shipping-inventory`](https://packagist.org/packages/netresearch/module-shipping-inventory) if you experience issues with Magento Inventory (MSI) stock deductions when creating shipping labels.

<span class="toc-anchor anchor-level-2" id="requirements-for-operation"></span>
## Requirements for Operation

The extension communicates with the GLS WebAPI. A GLS business customer contract is required for  testing the integration in sandbox mode as well as using it in production.

You are not yet a GLS business customer and would like to receive an individual offer? Simply use the option which is most convenient for you:

* [online form](https://www.gls-pakete.de/en/business-shipping/become-a-business-customer)
* email to telesales@gls-germany.com
* +49 (0) 6677 / 646 38 6000 (Mon.–Fri. 8:00 a.m. to 5:00 p.m.)

The following information is required to configure the extension:
* **GLS WebAPI User**
* **Password**
* **Customer-ID**
* **Contact-ID**

![gls_account_settings](uploads/267bee7e0d24e3a029427a32bad87de2/gls_account_settings.png)

<span class="toc-anchor anchor-level-2" id="scenarios"></span>
## Scenarios

The following section describes common use-cases of shipping fulfillment. The individual chapters describe common requirements and how to achieve them.

<span class="toc-anchor anchor-level-3" id="how-to-check-out-with-gls-shipping"></span>
### How to check out with GLS Shipping

<span class="toc-anchor anchor-level-4" id="store-configuration"></span>
#### Store Configuration

The extension supports shipping from Germany only. It is essential to have the store configuration set up accordingly:

```
Stores → Configuration → General → General → Store-Information
```

* Store Name
* Store Contact Telephone

```
Stores → Configuration → Sales → Shipping Settings → Origin
```

* Country (must be Germany)
* Region / State
* ZIP / Postal Code
* City
* Street Address

Note that all addresses must be valid. Data like "test street 1234" will not work.

<span class="toc-anchor anchor-level-4" id="rates-configuration"></span>
#### Rates Configuration

The extension _GLS Shipping_ does not provide shipping rates calculation on its own. Instead, any installed delivery method can be configured as per individual requirements and linked to GLS. To set up rates for checkout, navigate to the *Delivery Methods* configuration section. The following example uses the built-in *Flat Rate* shipping method.

```
Stores → Configuration → Sales → Delivery Methods → Flat Rate
```

Configure the rates according to the method's capabilities. Make sure the method itself (in this example _Flat Rate_) is **not enabled**. Otherwise, the configured rates will be offered to consumers in addition to GLS – but without the option to create shipping labels for the order. _GLS Shipping_ uses the values defined here even in deactivated state.

![gls_flatrate_settings](uploads/2734832fd1aa108dc5e8b2230ab98e0d/gls_flatrate_settings.png)

Preparing other delivery methods for use with _GLS Shipping_ works in the same manner. Only one shipping method can be configured to serve as rates provider for _GLS Shipping_ at the same time.

<span class="toc-anchor anchor-level-4" id="module-configuration"></span>
#### Module Configuration

In order to enable _GLS Shipping_ with the prepared delivery method, navigate to the module configuration.

```
Stores → Configuration → Sales → Delivery Methods → GLS Shipping
```

In the *General Settings* section, enable _GLS Shipping_ by ticking the checkbox "Offer GLS Shipping as a shipping method in the checkout". Note that this only controls the shipping method availability in checkout. Actions succeeding order placement (shipment processing and tracking) are available regardless of this setting.

![gls_general_settings_activation](uploads/6a47647b73dc8d2b0a2777cb1de11eea/gls_general_settings_activation.png)

In the *Checkout Presentation* group, select the offline shipping method to be used for rates calculation (in this example: *Flatrate*).

![gls_checkout_display](uploads/5d12c5f4732182776a0e925b1e01b161/gls_checkout_display.png)

The display titles of the delivery method can also be changed here if desired.

<span class="toc-anchor anchor-level-3" id="how-to-use-cash-on-delivery"></span>
### How to Use Cash on Delivery

GLS offers cash on delivery payment for parcels.

The collected amount will be transferred to the bank account associated with your GLS account. Please contact your GLS account representative to make additions or changes regarding your bank account.

For the use with _GLS Shipping_, installed payment methods must be explicitly marked as cash on delivery method. If the customer places an order with one of these methods, then a CoD indicator (*CASHSERVICE*) will be visible on the shipping label, and the courier will collect the payment from the recipient.

```
Stores → Configuration → Sales → Shipping Settings → Parcel Processing
```

![gls_cod_settings](uploads/58313b65e19594e84d48c4e023cb4121/gls_cod_settings.png)

In the field "Cash On Delivery Payment Methods", select those payment methods that should lead to the order amount being collected by GLS. The field "Cash on Delivery Reason for Payment" is used to configure a text that is going to be used when GLS transfers the collected amount to your bank account. Placeholders will be replaced by the respective order's actual values.

Please note that payment methods marked as cash on delivery payment will be disabled during checkout if

* CoD payment is not supported for the customer's destination country, or
* incompatible value-added services were selected (e.g. place of deposit).

> Note that orders with CoD payment cannot be split into multiple partial shipments.

<span class="toc-anchor anchor-level-3" id="how-to-create-a-domestic-shipping-label"></span>
### How to Create a Domestic Shipping Label

As soon as the [module configuration](#how-to-check-out-with-gls-shipping) was completed, orders can be placed using the GLS shipping method.

![gls_orders_grid](uploads/681da7989cdb02d0b5cd8c740fc58703/gls_orders_grid.png)

In order to retrieve a GLS shipping label, open one of these orders in the Magento admin panel and navigate to the *New Shipment* page. Specify the item quantities to ship and check the *Create Shipping Label* box.

```
Sales → Orders → View → Ship
```

When clicking the *Submit Shipment…* button, the GLS packaging popup opens. This form allows to allocate the shipment's items to parcels and to specify further shipping options.

![gls_new_shipment](uploads/3844f0a806e5f0009de6c5e9cfd62841/gls_new_shipment.png)

> Note that item allocation to different parcels will result in multiple shipping labels with no reference to each other. So-called *multi-colli* shipments are currently not supported by GLS.

The packaging popup is prefilled with default values from the catalog (product attributes, e.g. weight) and store configuration (e.g. weight unit). If everything is set up properly, the shipping label is just one click away: Review the form items and submit using the *Create Shipping Label* button.

![gls_packaging_popup_domestic](uploads/66da393733b9131dfd48435337d3f766/gls_packaging_popup_domestic.png)

For domestic shipments, the most important parameters are:

* item weight
* package tare weight

It is not necessary to specify these weight properties for every order again. The product weight can be prepared in the catalog and the tare weight can be specified in the module configuration:

```
Catalog → Products → Edit → Weight
```

![gls_product_weight](uploads/f8ca832f317e94e14cbe13504b00a691/gls_product_weight.png)

```
Stores → Configuration → Sales → Shipping Settings → Parcel Processing → Packages
```

![gls_predefined_packages](uploads/86469e43650ed87e9c4f27a537bd283e/gls_predefined_packages.png)

The sender's address printed on the shipping label is part of your (external) GLS account settings. In order to use the configured shipping origin as shipper address instead, check the option "Use Alternative Shipper Address" in the module configuration:

```
Stores → Configuration → Sales → Delivery Methods → GLS Shipping → Defaults for Label Creation
```

In case a shipment was already created without booking a GLS shipping label, the packaging popup can be accessed again from the shipment details page:

```
Sales → Shipments → View → Shipping and Tracking Information → Create Shipping Label...
Sales → Orders → View → Shipments → View → Shipping and Tracking Information → Create Shipping Label...
```

<span class="toc-anchor anchor-level-3" id="how-to-create-international-shipping-labels"></span>
### How to Create International Shipping Labels

Creating a cross-border (international) shipment is similar to [domestic shipments](#how-to-create-a-domestic-shipping-label). In the packaging popup, the additional form field _Incoterm_ appears. A default value for this field can be set via module configuration:

```
Stores → Configuration → Sales → Delivery Methods → GLS Shipping → Defaults for Label Creation → Incoterm
```

> The Incoterm 18 is purely for shipping to the UK (goods with value up to 135 GBP). This value should therefore only be used as default for the autom. mass actions, if this actually corresponds to your use case. For other destination relations the Incoterm 18 has no function.

<span class="toc-anchor anchor-level-3" id="how-to-access-shipping-labels"></span>
### How to Access Shipping Labels

Shipping label PDFs can be accessed either individually per shipment or combined for multiple shipments (mass action).

To access an individual shipment's label(s), go to the shipment details page and click the *Print Shipping Label* button in the *Shipping and Tracking Information* section.

```
Sales → Shipments → View
Sales → Orders → View → Shipments → View
```

![gls_print_label](uploads/d0c5faf7165ef846468f3993188f0645/gls_print_label.png)

![gls_national_label](uploads/7bc9c2b63fb6bb00acaed3e670328360/gls_national_label.png)

To access the shipping labels for multiple shipments at once

* navigate to either the orders list or shipments list,
* select the desired orders or shipments, and
* execute the *Print Shipping Labels* mass action.

```
Sales → Shipments
```

![gls_print_label_shipments_bulk](uploads/bd975787515a3339d803c07999888576/gls_print_label_shipments_bulk.png)

```
Sales → Orders
```

![gls_print_label_orders_bulk](uploads/761bc79a66826a69939813d62f4169f1/gls_print_label_orders_bulk.png)

Please note that only shipping labels which are already stored in the shop system can be accessed.

<span class="toc-anchor anchor-level-3" id="how-to-offer-value-added-services-to-recipients"></span>
### How to Offer Value-added Services to Recipients

GLS offers optional [value-added services](https://www.gls-pakete.de/en/business-shipping/national-shipment) to parcel recipients. In the module configuration, you can specify which services should be offered in checkout:

```
Stores → Configuration → Sales → Delivery Methods → GLS Shipping → Shipping Options for Buyers in Checkout
```

![gls_checkout_services](uploads/3a894c02004a193314c9cc870210e088/gls_checkout_services.png)

* The *FlexDeliveryService* transfers the buyer's email address to GLS. GLS informs your recipients about the expected delivery and provides a variety of delivery options.
* With *DepositService*, users can specify an alternative delivery location for their shipment. GLS will drop off the package at the recipient's desired location.
* With *Guaranteed24Service*, users can order delivery on the next working day (except Saturdays) – Germany-wide, excluding islands. To allow delivery in time, the parcel must be handed over to GLS on the same day. The module configuration setting "Latest Order Time for Same-Day Dispatch" is used to decide whether the service can be offered to the buyer or not.

Additional services may impact the actual shipping cost. As a merchant, you can decide to pass on the cost reduction or surcharge to your customers by specifying adjustment amounts in the module configuration. Shipping cost adjustments will be displayed as separate amount in checkout and order totals.

> Note that discounts are only applied up to the configured shipping amount. That is, the sum of shipping amount and service adjustment will never fall below 0 (zero).

The aforementioned value-added services are only available in checkout. They cannot be booked with admin orders. When creating the shipping label, the user's selection can only be disabled completely. Service details, such as the selected place of deposit, cannot be changed.

<span class="toc-anchor anchor-level-3" id="how-to-book-value-added-services-as-merchant"></span>
### How to Book Value-added Services as Merchant

In addition to the value-added services available to parcel recipients, GLS also offers services to parcel senders. The extension _GLS Shipping_ integrates the following services:

* With _LetterboxService_ booked, GLS delivers directly to the mailbox without the recipient's signature, if desired. Delivery to a mailbox is, of course, only possible for shipments that fit into a mailbox. The decision on this is the responsibility of the merchant.
* With _ShopReturnService_ booked, you receive an additional return shipment label to be enclosed with the parcel. In case of a return, the recipient can drop off the parcel at any of the more than 5,500 GLS ParcelShops.

These services can be selected when creating a shipping label via the packaging popup:

![gls_addional_services_merchant_popup](uploads/babb6425fef14fd66f457e1aea151b21/gls_addional_services_merchant_popup.png)

To simplify recurring selection of services, default settings can be configured in the module configuration.

```
Stores → Configuration → Sales → Delivery Methods → GLS Shipping → Defaults for Label Creation
```

![gls_addional_services_merchant](uploads/937d5ba370b659a798f0776e685b05b5/gls_addional_services_merchant.png)

Per default, the address configured as shipping origin will be used as return shipment recipient. To have return shipments sent back to a different address, check the "Use Alternative Returns Address" box in the module configuration and specify the desired address.

```
Stores → Configuration → Sales → Delivery Methods → GLS Shipping → Defaults for Label Creation
```

<span class="toc-anchor anchor-level-3" id="how-to-track-a-shipment"></span>
### How to Track a Shipment

To follow delivery progress, follow the link to the GLS parcel tracking website via the Magento tracking popup:

Admin panel users:

```
Sales → Orders → View → Shipping & Handling Information Section → Track Order
Sales → Orders → View → Shipments → View → Shipping and Tracking Information Section → Track this shipment
Sales → Orders → View → Shipments → View → Shipping and Tracking Information Section → [Tracking Number]
Sales → Shipments → View → Shipping and Tracking Information Section → Track this shipment
Sales → Shipments → View → Shipping and Tracking Information Section → [Tracking Number]
```

Registered users in shop frontend:

```
My Account → My Orders → Order Shipments → Track All Shipments
My Account → My Orders → Order Shipments → Track this shipment
My Account → My Orders → Order Shipments → [Tracking Number]
```

Guests in shop frontend:

```
Orders and Returns → Order Shipments → Track All Shipments
Orders and Returns → Order Shipments → Track this shipment
Orders and Returns → Order Shipments → [Tracking Number]
```

![gls_tracking_information](uploads/0718b0bfb80aeba80302ea1df4fb4f19/gls_tracking_information.png)

<span class="toc-anchor anchor-level-3" id="how-to-batch-process-shipments-%28mass-action%29"></span>
### How to Batch Process Shipments (Mass Action)

Creating shipments manually can be time-consuming for merchants with a high shipment volume. To solve this problem, the extension allows batch processing shipments either manually or fully automated.

Both variants require product attributes and module configuration defaults (additional services, customs settings, etc.) to be properly set. Shipments that require merchant interaction (because required shipping options are not pre-configured) cannot be mass-processed.

To process a list of orders manually, navigate to the orders list, select the orders to process, and use the *Create Shipments* mass action:

![gls_shipments_grid_mass_create](uploads/0e8081fbc853e265457148981c245ea5/gls_shipments_grid_mass_create.png)

To process all pending orders automatically, [set up cron](https://devdocs.magento.com/guides/v2.3/config-guide/cli/config-cli-subcommands-cron.html#create-or-remove-the-magento-crontab) and configure automated shipping label processing via

```
Stores → Configuration → Sales → Shipping Settings → Batch Processing → Shipping Label Automation
```

When using cron for fully automated processing, it is highly recommended to keep an eye on [label statuses](#how-to-review-order-fulfillment-status) to avoid accumulation of failed label requests.

<span class="toc-anchor anchor-level-3" id="how-to-cancel-a-shipment"></span>
### How to Cancel a Shipment

Labels created via the GLS WebAPI are due for payment during the next billing cycle – regardless of whether they were used or not. This does not apply to return shipment labels. The latter must only be paid for if they were actually used to return a parcel.

Regular labels can be cancelled free of charge as long as the billing cycle is not completed. To do so, navigate to the shipment details page and click the *Cancel Labels* button in the main actions toolbar:

```
Sales → Shipments → View
Sales → Orders → View → Shipments → View
```

If the cancellation of the shipment's tracking numbers did not entirely fail at the web service, then all GLS labels and tracks created for this shipment will be cancelled and removed. It is not possible to cancel individual labels of a multi-package shipment because Magento does not allow to recreate them individually.

Note that in the rare case of partial success (i.e. some of the shipment's tracking numbers could be cancelled but others could not) the labels and tracks will still be deleted from the system.

<span class="toc-anchor anchor-level-3" id="how-to-review-order-fulfillment-status"></span>
### How to Review Order Fulfillment Status

The Magento order status does not reflect whether or not a shipping label was created for an order. To overcome this, the extension introduces a separate *Label Status* column to the orders list. The possible statuses are:

* *Pending*: Shipping labels for the order were either cancelled or not yet created. (grey)
* *Partial*: Shipping labels were successfully created for some order items. (yellow)
* *Processed*: Shipping labels were successfully created for all order items. (green)
* *Failed*: Shipping labels were requested but not successfully created. (red)

To display the label status column, enable it in the *Columns* grid action:

![gls_orders_grid_label_status_column](uploads/5d951a0c19b727d0f5db7b1739a5ec8c/gls_orders_grid_label_status_column.png)

To search for particular statuses, select them in the *Filters* grid action:

![gls_orders_grid_label_status_filter](uploads/b23e3196614b78b33c31cd71f74cf97d/gls_orders_grid_label_status_filter.png)

The icon shows the respective label status at first glance:

![gls_orders_grid_label_status](uploads/0b0eb62d76843e7ec342a83dd72cb764/gls_orders_grid_label_status.png)

<span class="toc-anchor anchor-level-2" id="data-privacy"></span>
## Data privacy

The _GLS Shipping_ extension sends user or recipient data to the GLS WebAPI for shipment fulfillment:

* To request a shipping label, the **recipient's address** is transmitted
* If the *FlexDeliveryService* service was selected, the **email address** is transmitted
* If the *DepositService* service was selected, the specified **place of deposit** is transmitted
* To request a return label, the **recipient's address** is transmitted

In addition to the Magento database schema, the extension stores consumer data in the following database tables:

* `nrshipping_recipient_street`: The `sales_order_address.street` field, split into parts (street name, street number, address addition)
* `nrshipping_quote_address_shipping_option_selection` and `nrshipping_order_address_shipping_option_selection`: value-added service details specified during checkout, e.g.
  * the specified **place of deposit** if the *DepositService* was selected
  * the notification **email address** if the *FlexDeliveryService* was selected

If logging has been enabled, the GLS log files in the Magento log directory may also contain the aforementioned data. Logging should be enabled for troubleshooting only, and the log files should be cleared regularly.

<span class="toc-anchor anchor-level-2" id="troubleshooting"></span>
## Troubleshooting

The *Label Status* column in the orders grid indicates when a label creation failed. This section describes different ways to track down and fix error causes. In case of any questions not answered in this section, please have a look at the [Support Portal (FAQ)](http://gls.support.netresearch.de/).

<span class="toc-anchor anchor-level-3" id="review-response-messages"></span>
### Review response messages

When requesting a shipping label manually via the packaging popup, then possible GLS WebAPI error messages are displayed right at the top.

![gls_error_message_packaging_popup](uploads/579d932168d4fc538bf807e8ebf132d3/gls_error_message_packaging_popup.png)

When requesting shipping labels via the orders grid's mass action, then possible GLS WebAPI error messages are displayed at the top of the page.

![gls_error_message_orders_grid](uploads/159ef6a6b08bc489c4acffb95017428a/gls_error_message_orders_grid.png)

During bulk label creation, error messages are also added to the respective order's comments history. This is helpful in fully automated cron context where no user interaction happens.

![gls_error_message_comments_history](uploads/03bef2004e86bc846740bebeb744423b/gls_error_message_comments_history.png)

<span class="toc-anchor anchor-level-3" id="review-log-files"></span>
### Review Log Files

The extension can be configured to log web service communication. Navigate to the module configuration and enable logging.

```
Stores → Configuration → Sales → Shipping Methods → GLS Shipping → General Settings → Logging
Stores → Configuration → Sales → Shipping Methods → GLS Shipping → General Settings → Log Level
```

The *Log Level* setting allows to filter the messages by severity:

* Errors: Failed interaction with the web service
* Info: Failed and successful interaction with the web service (all API communication)

> Please note that the log level "Info" should only be set when solving problems, as this can lead to very large log files!

![gls_logging](uploads/3a4b736370af116a142bc2033def2628/gls_logging.png)

Log files can be found in the Magento log directory:

* `var/log/gls_shipping.log`

<span class="toc-anchor anchor-level-3" id="resolve-errors"></span>
### Resolve Errors

At first, make sure that the [web service credentials are configured](#requirements-for-operation) in the module configuration.

In case the error message does not point to a general communication problem but instead indicates issues with a certain order, then the cause is in most cases a problem with the shipment data. Input data for label creation are assembled from the store configuration, module configuration, sender and recipient address, and the product catalog.

* The sender's address, if transmitted to the web service, is configured in the Magento shipping settings.
* The recipient address can be edited via the order detail page or the shipment detail page.
* Other shipping settings can be modified in packaging popup when creating the label manually.

<span class="toc-anchor anchor-level-2" id="uninstallation"></span>
## Uninstallation

Please see the file `README.md` for detailed uninstallation instructions.

<span class="toc-anchor anchor-level-2" id="technical-support"></span>
## Technical Support

In case of questions or problems, please have a look at the [Support Portal](https://gls.support.netresearch.de) first: https://gls.support.netresearch.de

If the problem cannot be resolved, you can contact the support team via the Support Portal or by sending an email to [gls.support@netresearch.de](mailto:gls.support@netresearch.de)
