
**Applied to:** 🟢 Fred Office, 🟢 RMS, 🟢 RMH, 🔴 Groups

**Frequency:** Ad-hoc

***

# Overview
API creates a sales order in RMS/RMH to mimic the sales transaction. This uses a specific tender and require knowledge of which POS register to process this to.
Products are located via HQID first, then Barcode second.
Once a match is established, no further matching attempts will be provided.
Unmatched items (where the local item cannot be found) will not be added to the sale.

# Usage Intentions

APIs are provided to enable ... . 
APIs are intended to be used in an ad-hoc/on-demand manner.

Some words about user's workflow end to end?

# Configuration

The following needs to be configured for eCom sales to be processed: 

* Auto Charge register set (in Fred Office)
* Auto Chare Cashier set (in Fred Office)
* Ecommerce Fallback item (in Fred Office)
* Ecommerce Tender (in RMH / RMS)

## Autocharge Register / Cashier 

**Note:** these will usually already be configured due to script processing rules.

* Load Fred Office and navigate to Tools => Script => Options 
* Select the Autocharge Tab 

Ensure that both the Autocharge Register and Autocharge Cashier are configured. 

***

1. Auto charge terminal
1. Auto charge cashier
1. ECOM Tender
Tender with code 'ECOM' should be manually created in POS
If not configured, API will return error 500 and a message 'No ECOM Tender type could be found in Fred Office'
1. Fallback item with code 'ECOM123'
If not configured, API will return error 500 and a message 'No ECOM123 fallback item exists'
If API can't match the item message 'HQID [...] or Barcode [...] not found. Falling back to ECOM123 item.' will be returned.

# Errors

If an order line can't be created, API will return a reason why.
The remaining lines will continue to be processed.

|Reason | Message|
|-|-|
|POS is not configured in Fred Office| Store Operations database cannot be located in Fred Office Connector |
|Integration requires configured auto charge cashier in Fred Office|No auto charge cashier could be found in Fred Office|
|Integration requires configured auto charge register | No auto charge register could be found in Fred Office||
|Integration requires GST Tax code present in Fred Office| No GST Tax could be found in Fred Office||
|Integration requires Tender with code 'ECOM' in POS|No ECOM Tender type could be found in Fred Office|
|Optional fallback item with Code 'ECOM123' doesn't exist in POS|No ECOM123 fallback item exists|
|API can't match the item bacsed in hqid and Barcode provided|HQID or Barcode not found. Falling back to ECOM123 item.|
|Something went wrong while creating a POS transaction |Transaction failed to create|
|Something went wrong while creating a POS transaction line |Transaction entry failed to create.|
|Transaction Successful.|Transaction Successful.|

# Development Portal
Detailed information to start developing using the Ecomm API is available at https://dev.fred.com.au/

You may require the provision of the following Subscription information.

# Keys and Subscriptions
To access the API you need two details:

Subscription Key (Ocp-Apim-Subscription-Key)
Fred Access Key (FredAccessKey)
The Subscription key provides access to an API. This will remain the same for the Dev API, regardless of the data accessed. The Fred Access Key provides access to Data. This will differ per store.

# Related Pages
[[Keys, Subscriptions and Parameters|Keys, Subscriptions and Parameters]]