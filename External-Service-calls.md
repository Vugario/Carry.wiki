# External Services
Integrations rely on a concept named "External Services". This means that you provide us with the url to your API. We will call your API when information is required or actions are performed. For example, when shipping methods need to be fetched we'll call your API.

## Endpoints
http://api.yourapp.com/{endpoint}

We fetch all available shipment methods
- POST /shipment_methods

When a shipment is created we notify you
- POST /shipment

We fetch the status of a shipment
- GET /shipment/{id}

Printing a shipping label
- GET /shipment/{id}/label