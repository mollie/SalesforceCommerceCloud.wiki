# Implementation Guide
The LINK integration was developed using Visual Studio Code together with the prophet plugin.
Open the project follow the steps:
* Make sure that node and npm are installed
* Go to the project root and enter “npm install” in the terminal
* After the install is complete, enter “npm run compile” to compile the css and js
* Upload the cartridges to the Business Manager

## Setup of Business Manager
### Setup Storefront Cartridges
The first thing to do is to setup the Storefront cartridges. The plugin exists out of 3 storefront cartridges. These cartridges will need to be added to Cartridge Path of the required Storefront Site(s).

| Name                | Purpose                                                                                         |
| ------------------- | ----------------------------------------------------------------------------------------------- |
| int_mollie          | Contains all the business logic pertaining order and payment management through the Mollie API. |
| int_mollie_sfra     | Contains Payment and Checkout controllers and templates.                                        |
| mollie_sfra_changes | Contains overwritten SFRA controllers and templates                                             |

It is important to add the cartridges in the following order. Insert these cartridges before app_storefront_base cartridge.

| Cartridge List                                 |
| ---------------------------------------------- |
| mollie_sfra_changes:int_mollie_sfra:int_mollie |

### Setup Business Manager Cartridges
When this is done, it is time to setup the Business Manager cartridges. There are 2 cartridges that you will need to be added to the cartridge path for the Business Manager.

| Name                | Purpose                                                                                                                                                                                                                                                                                                                                                                       |
| ------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| int_mollie          | Contains all the business logic pertaining order and payment management through the Mollie API.                                                                                                                                                                                                                                                                               |
| bm_mollie           | <ul><li>Contains a job to check for orders that have not been completed after 24 hours (configurable) and fails them. If by any chance the payment flow was completed for this order but failed, the order will be set to the complete status. </li><li> Contains custom Customer Service Centre actions per order. These actions will help maintaining the order. </li></ul> |
| app_storefront_base | Add this cartridge to provide the necessary business logic to the custom actions in the Customer Service Center                                                                                                                                                                                                                                                               |

It is important to add the cartridges in the following order.

| Cartridge List                           |
| ---------------------------------------- |
| bm_mollie:int_mollie:app_storefront_base |

### Import Data
The project also contains a data folder. This data folder contains jobs, custom attributes, services, payment processors and payment method required.

To import the data, follow the next steps:
1. Go to **Administration -> Operations -> Site Import & Export**
2. Under **Import & Export Files** click on Upload
3. Upload the **mollie-site-export.zip**
4. Import the uploaded file

## Configuration
### Configure Mollie Preferences
After importing the data, the Mollie settings dashboard is available. This dashboard contains all global Mollie settings and is located under:  **Merchant Tools -> Site Preferences -> Mollie Settings.**

![Configure Mollie Preferences](images/configure_mollie_preferences.png)

These are all the settings that all configurable. Make sure to create an API user in the Mollie back office.

| ID                                                                           | Type            | Description                                                                                                                                                                                                                            |
| ---------------------------------------------------------------------------- | --------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Environment (mollieEnabledMode)                                              | Set of Strings  | Environment used (TEST/LIVE). In TEST mode “API Key Test” will be used, in LIVE mode “API Key Live” will be used.                                                                                                                      |
| API Key Test (mollieBearerTestToken)                                         | String          | This API Key will be used when “Environment” is set to TEST. You can find your API key in your Mollie Profile, it starts with live. https://www.mollie.com/dashboard/org_9306261/developers/api-keys                                   |
| API Key Live (mollieBearerToken)                                             | String          | This API Key will be used when “Environment” is set to LIVE. You can find your API key in your Mollie Profile, it starts with test. https://www.mollie.com/dashboard/org_9306261/developers/api-keys                                   |
| Profile ID (mollieProfileId)                                                 | String          | You can find your Profile ID in your Mollie Profile:  https://www.mollie.com/dashboard/org_9306261/developers/api-keys                                                                                                                 |
| Default Method (mollieDefaultEnabledTransactionAPI)                          | Set of String   | The default enabled method API (Orders/Payment). Read more about the differences between the Payment and Orders API: https://docs.mollie.com/orders/why-use-orders                                                                     |
| Default order expiry days (mollieDefaultOrderExpiryDays)                     | Set of Integers | Default expiry days for orders created with the Orders API.                                                                                                                                                                            |
| Use Single Click Payments for Credit Cards (mollieEnableSingleClickPayments) | Boolean         | Indicates if Single Click Payments are enabled. Read more about Single Click Payments and how it improves your conversion. https://help.mollie.com/hc/en-us/articles/115000671249-What-are-single-click-payments-and-how-does-it-work- |
| Use Mollie Components for Credit Cards (mollieComponentsEnabled)             | Boolean         | Indicates if Mollie Components are enabled. Read more about Mollie Components and how it improves your conversion. https://www.mollie.com/en/news/post/better-checkout-flows-with-mollie-components                                    |
| Use QR code (mollieEnableQrCode)                                             | Boolean         | Indicates if the QR code feature is enabled. Read more about QR code and how it improves your conversion. https://docs.mollie.com/payments/qr-codes                                                                                    |
| Log category (mollieLogCategory)                                             | String          | Log category used by SFCC. The log category can be selected under: "Administration -> Operations -> Custom Log Settings".                                                                                                              |

### Configure Services
It is necessary to configure the correct Mollie service credentials.
1. Go to **Administration -> Operations -> Services**
2. If the import was successful, you should see the following services
![Services Overview](images/services_overview.png)
3. Go to the **Mollie Credentials**
4. Fill in the correct URL 

### Configure Payment Methods
#### Validating Payment Methods
Validate that the payments methods were imported correctly.
1. Go to **Merchant Tools -> Ordering -> Payment Methods**
2. There should be a list that contains the following payment methods
![Paymentmethods Overview](images/paymentmethod_overview.png)
3. These payment methods should be linked to the **MOLLIE_ECOM_DEFAULT** payment processor. If the payment method uses Mollie components use **MOLLIE_ECOM_CREDIT** instead. For QR code support (bancontact) use the **MOLLIE_ECOM_QR** payment processor.

#### Localizing payment methods
Payment methods are localizable, this means that you can, for example, change the payment method name for each locale/language. This can be done by switching the “Language” select to the desired locale/language.

The following fields are localizable:
1. Name
2. Description

![Paymentmethods Details](images/paymentmethod_details.png)

#### Sorting payment methods
Payment methods can be sorted. This order will be used for displaying the payment methods in the checkout. Take the following steps to change the order of the payment methods:
1. Click on Sort Order
2. Drag the payment method to the desired place
3. Click on Sort Order again
4. Click on Apply

![Paymentmethods Details](images/paymentmethod_sorting.png)

#### Description Field
The description field is used to generate a description for payments created with the Payment API. String interpolation is used to generate a unique description for each payment.
| ID                   | Description                                                                                            |
| -------------------- | ------------------------------------------------------------------------------------------------------ |
| {orderNumber}        | The Salesforce order number (dw.order.Order.orderNo)                                                   |
| {storeName}          | The site name configured under: **Administration -> Sites -> Manage Sites -> (Click on site) -> Name** |
| {order.reference}    | The order reference (dw.order.Order.customerOrderReference)                                            |
| {customer.firstname} | The billing address first name (dw.order.OrderAddress.firstName)                                       |
| {customer.lastname}  | The billing address last name (dw.order.OrderAddress.lastName)                                         |
| {customer.company}   | The billing address company (dw.order.OrderAddress.companyName)                                        |

![Paymentmethods Description Field](images/paymentmethod_description_field.png)

Example order:
* First name: John
* Last name: Doe
* Order number:
* Store name: RefArch

The description can be found under: **Merchant Tools -> Ordering -> Orders -> (select order) -> Payment tab.**

#### Pay after delivery payment methods
Pay after delivery payment methods
Pay after delivery payment methods such as Klarna Pay later or Klarna Slice it require the Orders API and cannot be used with the Payments API. This is because Klarna needs the order information to do a risk assessment.

#### Bank transfer payment method
After using bank transfer as payment method, the payment information needed for the user to complete the payment like bank BIC, bank name, etc... will be saved on the **molliePaymentDetails** attribute and will be visible on both the confirmation and order details page.

The **molliePaymentDetails** attribute is located at: **Merchant Tools -> Ordering -> Orders -> (select order) -> Payment tab.**

#### Voucher payment method
The voucher payment method becomes visible when the basket contains one or more products that have filled in the **mollieProductCategory** attribute. The **mollieProductCategory** attribute is available on both the product page and payment method.

*Note that the product attribute is leading and will overwrite the payment method attribute when filled in.*

The **mollieProductCategory** for products can be found at **Merchant Tools -> Products and Catalogs -> Products -> (select product) -> Mollie product category**

For more information about the voucher payment method visit: https://help.mollie.com/hc/en-us/sections/360004838160-Vouchers

#### QR code feature

The QR code feature can be enabled on the Mollie settings page located at **Merchant Tools -> Site Preferences -> Mollie Settings**. After enabling the general setting, the payment processor of the payment method located at **Merchant Tools -> Ordering -> Payment Methods** has to be changed to **MOLLIE_ECOM_QR**.

![Payment Methods QR Code](images/paymentmethods_qr_code.png)

After selecting a payment method that is supported (bancontact) and placing the order, the QR code modal will show. Once the user scans the QR code and the payment is completed, the user will be redirected to the SFCC confirmation page.

<span class="color-red">*Note that the QR code feature is only supported on the Payments API. For now only bancontact has QR code support, iDeal and bank transfer support will be added in one of the upcoming releases.*</span>

For more information about the QR code feature visit: https://docs.mollie.com/payments/qr-codes

![Payment Methods Storefront QR Code](images/paymentmethods_storefront_qr_code.png)

#### Remaining attributes & settings

There are also some custom attributes available on the payment methods.

*Note that these payment specific attributes overwrite the general settings located under: Merchant Tools -> Site Preferences -> Mollie Settings*

| ID                                        | Type            | Description                                                                                                                                                                                  |
| ----------------------------------------- | --------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Payment method ID (molliePaymentMethodId) | String          | The payment id from Mollie                                                                                                                                                                   |
| Order expiry days (mollieOrderExpiryDays) | Enum-of-strings | expiry days for orders created with the Orders API.                                                                                                                                          |
| Method (mollieEnabledTransactionAPI)      | Enum-of-strings | enabled method API (Orders/Payment). Read more about the differences between the Payment and Orders API: https://docs.mollie.com/orders/why-use-orders                                       |
| Product category (mollieProductCategory)  | Enum-of-strings | Product category being used for the voucher payment method (meal/eco/gift). Read more about the voucher payment method here: https://help.mollie.com/hc/en-us/sections/360004838160-Vouchers |
