Integrations rely on a concept named "External Services". This means that you provide us with the url to your API. We will call your API when information is required or actions are performed. For example, when shipping methods need to be fetched we'll call your API.

## Endpoints
http://api.yourapp.com/{endpoint}

We fetch all available shipment methods
- POST /shipment_methods

When a shipment is created we notify you
- POST /shipment

We fetch the status of a shipment
- GET /shipment/{id}

Fetch special options (like signature on delivery, not at neighbors)
- GET /shipment/{id}/options

Printing a shipping label
- POST /labels
- POST /labels/bulk

### External service object
The externalService will receive a new field named `actions`. This describes what actions are available in the administration panel. A list with all available actions will be published at a later stage.

```json
{
  "type": "shipment",
  "name": "Your shipping service",
  "urlEndpoint": "https://api.yourdomain.com/",
  "rateEstimate": true,
  "isActive": true,
  "actions": [
    "shipment",
    "shipment.options",
    "shipment.status",
    "label.bulk",
    "label.bulk.retour",
  ]
}
```