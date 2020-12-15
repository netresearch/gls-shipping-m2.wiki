![gls_title_image](uploads/c0d42ee510fad245789d8db9b33a8c3a/gls_title_image.png)
# GLS Shipping (Official) for Magento 2

Plugin provider: **GLS Germany GmbH & Co. OHG**


## Table of content

[[_TOC_]]


## Subject

The extension GLS Shipping (Official) for Magento 2 offers them different shipping methods in the ordering process. The subsequent order processing with GLS parcel label can be done directly from Magento Admin Panel. The extension integrates the GLS WebAPI for package processing and cancellation into the order processing workflow of Magento.

Please note, GLS Shipping is a plugin for customers of **GLS Germany GmbH & Co OHG**.


## Requirements for productive operation

The extension communicates with the web services of the GLS WebAPI. The integration can be tested in sandbox mode.

To use the extension in productive operation, a contract as GLS business customer is required.

You are not yet a GLS business customer and would like to receive an individual offer? Simply use the option which is most convenient for you:

* [Become a GLS business customer online form](https://www.gls-pakete.de/en/business-shipping/become-a-business-customer)
* eMail to telesales@gls-germany.com
* +49 (0) 6677 / 646 38 6000 (Mon.–Fri. 8:00 a.m. to 5:00 p.m.)

The following information are required to configure the extension:
* **GLS WebAPI User**
* **Password**
* **Customer-ID**
* **Contact-ID**

![gls_account_settings](uploads/267bee7e0d24e3a029427a32bad87de2/gls_account_settings.png)

## Scenarios

The following section describes common use-cases of shipping fulfillment. The individual chapters describe common requirements and how to achieve them.

### How to check out with GLS Shipping

#### Store configuration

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

#### Rates configuration

In order to offer shipping with GLS to customers, at least one shipping method must be configured and linked to the extension. To configure a shipping method, navigate to the *Shipping Methods* section. The following example uses the built-in *Flat Rate* shipping method.

Navigate to the *Flat Rate* shipping method configuration:

```
Stores → Configuration → Sales → Shipping Methods → Flat Rate
```

The shipping cost is subject to your individual contract. Configure the rates according to the method's capabilities. **This sets the shipping price which will be collected from the customer**.

* Set the display name to be shown in the checkout. 
* Make sure the method itself (in this example *Flat Rate*) is **not enabled**. The shipping method *GLS Shipping* uses the values defined here even in the deactivated state. Otherwise, offer this standard Magento shipping method in the checkout additionally in parallel as an independent method (then without GLS linked services).

![gls_flatrate_settings](uploads/b27aaad39c58f2e533972e5b78f74608/gls_flatrate_settings.png)

Linking for GLS Shipping based on other shipping methods work adequately. Only one shipping method can be linked to GLS Shipping.

#### Module configuration

Navigate to the *GLS Shipping* method configuration.

```
Stores → Configuration → Sales → Shipping Methods → GLS Shipping
```

In the *General Settings* section, enable the shipping method by tick on the checkbox *Offer GLS Shipping as a shipping method in the checkout.* Note that this only controls the shipping method availability in the checkout. Features succeeding order placement (e.g. shipment processing, tracking) are available regardless of this setting.

![gls_general_settings_activation](uploads/6a47647b73dc8d2b0a2777cb1de11eea/gls_general_settings_activation.png)

In the *Checkout Presentation* group, select the offline shipping method to be used for rates calculation (in this example: *Flat Rate*).

![gls_checkout_display](uploads/ae3044ac3bddc374e5dd951a4f22b1a4/gls_checkout_display.png)

### How to use Cash on Delivery

GLS Shipping offers cash on delivery for parcel shipments.

The collected amount will be transferred to the standard bank account deposited in the GLS Business Customer Portal. Please contact your responsible GLS contact to make additions or changes regarding your deposited bank account.

#### Assign payment methods

In the module configuration, the desired payment method(s) must be linked to Cash on Delivery payments. If the customer places an order with one of these methods, a CoD indicator (*CASHSERVICE*) will be visible on the shipping label, and the courier will collect the payment from the recipient.

![gls_cod_printonlabel](uploads/aafce94b68db7a9f2b395ee843ac4dff/gls_cod_printonlabel.png)

```
Stores → Configuration → Sales → Shipping Settings → Parcel Processing
```

Select your desired *Cash On Delivery Payment Methods*.

![gls_cod_settings](uploads/58313b65e19594e84d48c4e023cb4121/gls_cod_settings.png)

The payment methods marked as *Cash on Delivery* will automatically be disabled in the checkout if

* CoD payment is not supported in the customer destination country, or
* incompatible value-added services are selected (e.g. delivery to a neighbor).

> Note that orders with CoD payment cannot be split into multiple partial shipments.


### How to create a domestic shipping label

When the [module configuration](#how-to-check-out-with-gls-shipping) is completed, orders can be placed using the GLS shipping method.

![gls_orders_grid](uploads/6552eb9f36a5c520c63c33a72d14ec2c/gls_orders_grid.png)

In order to retrieve a shipping label, a *shipment* must be created in the admin panel.

Navigate to the *New Shipment* page, select the items to ship. Adjust the quantities if you do not want to send the entire items of the order at once. Check the *Create Shipping Label* shipment option and push the *Submit Shipment…* button.

```
Sales → Orders → View → Ship
```

![gls_new_shipment](uploads/3844f0a806e5f0009de6c5e9cfd62841/gls_new_shipment.png)

When clicking the *Submit Shipment…* button, the GLS packaging popup opens. This form allows to allocate the shipment's items to parcels and specify the parameters.

![gls_packaging_popup_domestic](uploads/f6c32269b6279b9101f71a680c9505a4/gls_packaging_popup_domestic.png)

> Note that item allocation to different parcels will result in multiple shipping labels with no reference to each other. So-called *multi-colli* shipments are currently not supported by GLS.

The GLS packaging popup is prefilled with default values from the catalog (product attributes) and store configuration. If everything is set up properly, the shipping label is just one click away: Review the package parameters and submit using the *Create Shipping Label* button.

For domestic shipments, the most important parameters are

* item weight
* shipping product
* package tare weight

The item weight can be managed in the product catalog:

```
Catalog → Products → Edit → Weight
```
![gls_product_weight](uploads/f8ca832f317e94e14cbe13504b00a691/gls_product_weight.png)

For domestic orders, the following products are available:

**[BusinessParcel](https://www.gls-pakete.de/en/business-shipping/national-shipment)** for shipments up to 40 kilograms

* Width: max. 80 cm | Height: max. 60 cm | Length: max. 200 cm | Girth: max. 300 cm (circumference of the parcel plus longest side)

Package weight and dimensions can be configured in the module configuration:

```
Stores → Configuration → Sales → Shipping Settings → Parcel Processing → Packages
```

> If a shipment has already been created without booking a GLS shipping label, the packaging popup can be accessed again from the shipment details page:

```
Sales → Shipments → View → Shipping and Tracking Information → Create Shipping Label...
Sales → Orders → View → Shipments → View → Shipping and Tracking Information → Create Shipping Label...
```

### How to create international shipping labels

Creating a cross-border (international) shipment is similar to [domestic shipments](#how-to-create-a-domestic-shipping-label).

> :exclamation: **GLS Kontext**


### How to access shipping labels

Shipping label PDFs can be accessed either individually per shipment or combined for multiple shipments (mass-action).

#### Print individual shipment's labels

To access an individual shipment's labels, go to the shipment details page and click the *Print Shipping Label* button in the *Shipping and Tracking Information* section.

```
Sales → Shipments → View
Sales → Orders → View → Shipments → View
```

![gls_print_label](uploads/d0c5faf7165ef846468f3993188f0645/gls_print_label.png)

![gls_national_label](uploads/7bc9c2b63fb6bb00acaed3e670328360/gls_national_label.png)

#### Print multiple shipment's labels

To access the shipping labels for multiple shipments at once:

* navigate to either the order list or shipment list,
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

### How to offer optional value-added services (for recipients)

GLS Shipping offers package recipients optional value-added services. With the extension merchants can offer these services to the user (recipients) via the module configuration:

```
Stores → Configuration → Sales → Shipping Methods → GLS Shipping → Shipping Options for Buyers in Checkout
```

* The *FlexDeliveryService* transfers the buyer's email address to GLS. GLS informs your recipients about the expected delivery and provides a variety of delivery options.
* With *DepositService*, users can specify an alternative delivery location for their shipment. GLS will drop off the package at the recipient's desired location.
* With *Guaranteed24Service* users can order the guaranteed delivery on the next working day (except Saturdays) - Germany-wide.

These optional services increase your delivery probability or may be associated with additional costs. As a merchant, you can optionally assign the use of these services with corresponding price adjustments (surcharges or discounts) for your customers. If used, the price adjustment will be added to or deducted from the buyer's order amount and displayed as a separate line item in the order.

![gls_checkout_services](uploads/3a894c02004a193314c9cc870210e088/gls_checkout_services.png)

Value-added services are only available for users in checkout. They cannot be booked with admin orders. When creating the shipping label, the user's selection can only be disabled completely. (e.g. for the resolution of conflicts)

### How to book optional value-added services (for merchants)

Besides the optional value-added services for users (available during checkout), the extension allows merchants to book [additional services for shipments](https://www.gls-pakete.de/en/business-shipping/national-shipment):

* With *LetterboxService*, GLS delivers directly to the mailbox without the recipient's signature, if desired.
* With the *inserted GLS returns label*, you create the returns bill directly with the label creation and can place it directly in the parcel. For the return process, the recipient can drop off his package at any of the more than 5,500 GLS ParcelShops.

When creating a shipping label via the packaging popup, merchants can select which services to book with a shipment:

![gls_addional_services_merchant_popup](uploads/043e205610c1070757ddc4efff00382a/gls_addional_services_merchant_popup.png)

To simplify recurring selection of services, default settings can be configured in module configuration.

```
Stores → Configuration → Sales → Shipping Methods → GLS Shipping → Defaults for Label Creation
```

* *Put the return label in the parcel*
* *Use LetterboxService*

![gls_addional_services_merchant](uploads/937d5ba370b659a798f0776e685b05b5/gls_addional_services_merchant.png)

> :exclamation: **SCREENSHOT**

> :exclamation: **CHECK FOR TO BE INSERT SECTIONS**


### How to track a shipment

The extension enables consumers and merchants to track delivery progress directly within the application. The tracking popup can be accessed through the following paths:

* Admin panel users:

  ```
  Sales → Orders → View → Shipping & Handling Information Section → Track Order
  Sales → Orders → View → Shipments → View → Shipping and Tracking Information Section → Track this shipment
  Sales → Orders → View → Shipments → View → Shipping and Tracking Information Section → [Tracking Number]
  Sales → Shipments → View → Shipping and Tracking Information Section → Track this shipment
  Sales → Shipments → View → Shipping and Tracking Information Section → [Tracking Number]
  ```
* Registered users in shop frontend:

  ```
  My Account → My Orders → Order Shipments → Track All Shipments
  My Account → My Orders → Order Shipments → Track this shipment
  My Account → My Orders → Order Shipments → [Tracking Number]
  ```
* Guests in shop frontend:

  ```
  Orders and Returns → Order Shipments → Track All Shipments
  Orders and Returns → Order Shipments → Track this shipment
  Orders and Returns → Order Shipments → [Tracking Number]
  ```

The link to [GLS Parcel tracking](https://gls-group.eu/GROUP/en/parcel-tracking) is displayed in the pop-up window.

![gls_tracking_information](uploads/0718b0bfb80aeba80302ea1df4fb4f19/gls_tracking_information.png)


### How to batch process shipments (mass-action)

Creating shipments manually can be time-consuming for merchants with a high shipment volume. To solve this problem, the extension allows batch processing shipments either manually or fully automated.

Both variants require product attributes and module configuration defaults (additional services, customs settings, etc.) to be properly set. Shipments that require merchant interaction (e.g. because item weight is not configured in the catalog) cannot be mass-processed.

To process a list of orders manually, navigate to the order list, select the orders to process, and use the *Create Shipments* mass action:

![gls_shipments_grid_mass_create](uploads/ca971c3b5d904836d2e20ddbbb3cba05/gls_shipments_grid_mass_create.png)

To process all pending orders automatically

* [set up cron](https://devdocs.magento.com/guides/v2.3/config-guide/cli/config-cli-subcommands-cron.html#create-or-remove-the-magento-crontab) and
* configure automated shipping label processing via

```
Stores → Configuration → Sales → Shipping Settings → Batch Processing
```

When using cron for fully automated processing, it is highly recommended to keep an eye on shipment statuses to avoid accumulation of failed label requests.


### How to cancel a shipment

> :exclamation: **GLS Kontext**

Labels created via the GLS web service are liable for costs as soon as they are manifested – no matter if they end up being used or not. The shipment manifestation happens automatically every day in the GLS Business Customer Portal.

As long as shipment orders are not manifested, they can be cancelled at no charge. To cancel a shipment's labels, go to the shipment details page and click the *Cancel Labels* button in the main actions toolbar:

```
Sales → Shipments → View
Sales → Orders → View → Shipments → View
```

If the cancellation of the shipment's tracking numbers did not entirely fail at the web service, then all GLS labels and tracks created for this shipment will be cancelled and removed. It is not possible to cancel individual labels of a multi-package shipment because Magento does not allow to recreate them individually.

Note that in the rare case of partial success (i.e. some of the shipment's tracking numbers could be cancelled but others could not) the labels and tracks will still be deleted from the system.


### How to review order fulfillment status

The Magento order status does not reflect whether or not a shipping *label* was created for an order. To overcome this, the extension introduces a separate *Label Status* column to the order list. The possible statuses are:

* *Pending*: Shipping labels for the order were either cancelled or not yet created. (grey)
* *Partial*: Shipping labels were successfully created for some order items. (yellow)
* *Processed*: Shipping labels were successfully created for all order items. (green)
* *Failed*: Shipping labels were requested but not successfully created. (red)

To display the label status column, enable it in the *Columns* grid action:

![gls_orders_grid_label_status_column](uploads/5d951a0c19b727d0f5db7b1739a5ec8c/gls_orders_grid_label_status_column.png)

To search for particular statuses, select them in the *Filters* grid action:

![gls_orders_grid_label_status_filter](uploads/b23e3196614b78b33c31cd71f74cf97d/gls_orders_grid_label_status_filter.png)

The icon shows the respective label status at first glance:

![gls_orders_grid_label_status](uploads/8b00a6c84f29c918191bee749104ba1a/gls_orders_grid_label_status.png)


## Data privacy

> :exclamation: **GLS Kontext**

GLS Shipping extension sends user or recipient data and information to the GLS WebAPI web service for shipping fulfillment:

* To determine available additional services in the checkout, the **postal code** is transmitted
* To request a shipping label, the **recipient's address** is transmitted
* If the *FlexDeliveryService* service is selected, the **e-mail address** is transmitted
* If the *DepositService* service was selected, the specified **deposit location** will be transmitted
* To request a return label, the **recipient's address** is transmitted

In addition to the Magento database schema, the extension stores consumer data in the following database tables:

* `xxx_recipient_street`: The `sales_order_address.street` field, split into parts (street name, street number, address addition)
* `xxx_quote_address_shipping_option_selection` and `xxx_order_address_shipping_option_selection`: value-added service details specified in checkout, e.g.
  * If the *DepositService* was selected, the specified deposit location is saved

If logging has been enabled, the GLS log files in the Magento log directory may also contain the aforementioned data. Logging should be enabled for troubleshooting only, and the log files should be cleared regularly.

> :exclamation: **CHECK FOR TO BE INSERT SECTIONS**

## Troubleshooting

The *Label Status* column in the orders grid indicates when a label creation failed. This section describes different ways to track down and fix error causes. In case of any questions not answered in this section, please have a look at the [Support Portal (FAQ)](http://gls.support.netresearch.de/).

### Review response messages

Error responses from the GLS web service are added to the order comments history.

> :exclamation: **SCREENSHOT**

> :exclamation: **CHECK FOR TO BE INSERT SECTIONS**


### Review log files

> :exclamation: **GLS Kontext**

The extension can be configured to log web service communication. Navigate to the module configuration and enable logging.

```
Stores → Configuration → Sales → Shipping Methods → GLS Shipping → General Settings → Logging
Stores → Configuration → Sales → Shipping Methods → GLS Shipping → General Settings → Log Level
```

The *Log Level* setting allows to filter the messages by severity:

* Errors: Requests that failed to create a label
* Info: *Errors* + *Warnings* + Requests that succeeded to create a label with no issues
  * Please note: This log level should only be set when solving problems, as this can lead to very large log files!

![gls_logging](uploads/3a4b736370af116a142bc2033def2628/gls_logging.png)

Log files can be found in the Magento log directory:

* `var/log/gls_paket.log`

> :exclamation: **CHECK FOR TO BE INSERT SECTIONS**

## Uninstallation

Please see the file `README.md` for detailed uninstallation instructions.

## Technical Support

In case of questions or problems, please have a look at the [Support Portal](https://gls.support.netresearch.de) first: https://gls.support.netresearch.de

If the problem cannot be resolved, you can contact the support team via the Support Portal or by sending an email to [gls.support@netresearch.de](mailto:gls.support@netresearch.de)