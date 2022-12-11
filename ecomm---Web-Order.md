**Applied to:** 🟢 Fred Office, 🟢 RMS, 🟢 RMH, 🔴 Groups

[[_TOC_]]

# Configuration

1. Auto charge terminal
1. Auto charge cashier
1. ECOM Tender
Tender with code 'ECOM' should be manually created in POS
If not configured, API will return error 500 and a message 'No ECOM Tender type could be found in Fred Office'
1. Fallback item with code 'ECOM123'
If not configured, API will return error 500 and a message 'No ECOM123 fallback item exists'

If API can't match the item message 'HQID [...] or Barcode [...] not found. Falling back to ECOM123 item.' will be returned.

# Errors

|Reason | Message|
|-|-|
|POS is not configured in Fred Office| Store Operations database cannot be located in Fred Office Connector |
|Item with Code 'ECOM123' doesn't exist in POS|No ECOM123 fallback item exists|
|Tender with code 'ECOM' doesn't exist in POS|No ECOM Tender type could be found in Fred Office|
|-|-|