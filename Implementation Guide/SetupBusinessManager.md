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
