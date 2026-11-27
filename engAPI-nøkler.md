# API Keys in Grep

> For Norwegian, see [[API-nøkler]]

Since autumn 2026, the Norwegian Directorate for Education and Training (Udir) has introduced API keys for access to Grep data (REST, not SPARQL). This is done to ensure stable operations, give better insight into usage patterns, and simplify technical support for our users.

> Enforcement of API keys has started. [See the timeline further down on this page](#timeline-for-introduction)

## How to get an API key
All users of the REST API must register and generate a key via our portal:

👉 **[API management portal (Azure API Management)](https://grep-apikeys.udir.no/)**

### Steps:
1. [Sign in or register a new user in the portal](https://grep-apikeys.udir.no/).
2. Select the product "Ubegrenset tilgang" ("Unlimited access"). We will only have one product.
3. Create a subscription, and preferably enter your company name or the name of your product.<br>
Naming tip: "Grep" is a bad name, "Lånekassen prod" is a good name. The point is that we can easily recognise you and know whom to contact if we need to.
4. You will be assigned a **Primary Key** and a **Secondary Key** (both can be used) after manual approval by us. Subscriptions are approved manually by the Grep team, so please expect it to take some time, especially outside office hours. You can use the API without a key in the meantime, but calls are then throttled (see the [timeline](#timeline-for-introduction)).

## Implementation
The key must be included as an HTTP header in all requests.

* **Header name:** `x-api-key`
* **Value:** `your_api_key_here`

### Example (REST):
`GET https://data.udir.no/kl06/v201906/aarstrinn/aarstrinn1`  
`Header: x-api-key: 123456789abcdef...`


---

## Timeline for introduction
We followed a phased plan with a transition period over the summer, so that all users had time to adapt their systems:

| Date | Phase | Effect |
| :--- | :--- | :--- |
| **1 June 2026** | **Launch** | API keys became available. Use was optional, but strongly recommended. |
| **3 August 2026** | **Notification** | Direct follow-up to identify heavy consumers who were still running anonymously. |
| **1 October 2026** | **Enforcement** | Anonymous calls (without a key) are restricted via **rate limiting** (approximately 100 calls per 60 seconds, or about 1.6 per second). |

## Why are we introducing this?
* **Better support:** We can identify who is sending a request and provide targeted help when errors occur.
* **Stability:** We can limit (throttle) traffic from individual consumers who unintentionally overload the service.
* **Security:** Protection against misuse and safeguarding service quality for everyone.

Got your key? Try the calls in [[Recipes for the REST API|engOppskrifter]]. Not working as expected? See [[Troubleshooting and limitations of the REST API|engFeilsøking]].

---
*Our ref: GREPF-2653 and GREPF-2838*