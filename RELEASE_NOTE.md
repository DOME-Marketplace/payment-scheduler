# Release Notes

**Release Notes** of the *Payment Scheduler* software:

### <code>2.0.7</code> :calendar: 30/11/2026
**Improvements**
* Enhanced JSON serialization by adding support for Gson @SerializedName annotations in Jackson ObjectMapper.

### <code>2.0.6</code> :calendar: 08/10/2026
**Improvements**
* Manage different clienId in the lear-credential JSON payload (both `credentialSubject->mandate->mandatee` and `sub` attribute)

### <code>2.0.5</code> :calendar: 05/10/2026
**BugFixing**
* Add `PaymentException` class
* Retrieve clientId from `credentialSubject->mandate->mandatee` instead of `sub` attribute


### <code>2.0.4</code> :calendar: 22/07/2026
**BugFixing**
* Updated `handlePaymentStatus` method in `PaymentNotifyController` to fix bug

### <code>2.0.3</code> :calendar: 27/04/2026
**BugFixing**
* Updated restClient request to the Payment service

### <code>2.0.2</code> :calendar: 19/02/2026
**BugFixing**
* Improved filtering of CustomerBill(s) by StateValue (NEW or PARTIALLY_PAID)
* Usage of the new `Brokerage Utils` version: `2.2.8`.

### <code>2.0.1</code> :calendar: 12/01/2026
**BugFixing**
* Duplicate code removed

### <code>2.0.0</code> :calendar: 22/12/2025
**Improvements**
* Usage of the `getChecksOnSelf` from `AbstractHealthService` of last version of `brokerage-utils`.
* Usage of the `AbstractMarkdownGenerator` class to generate `REST_APIs.md`.
* Updated code to manage payment of CustomerBill(s) with state `NEW` or `PARTIALLY_PAID`.

### <code>1.2.5</code> :calendar: 30/10/2025
**Improvements**
* Usage of the new `Brokerage Utils` version: `2.2.0`.
* Usage of `AbstractHealthService` class from `Brokerage Utils` to manage **getInfo()** and **getHealth()** features.
* Add `TmfApiConfig` class to avoid loading the **TMFourm APIs** objects every time they are used in service classes.
* Add `TrailingSlashFilter` filter to remove trailing slash from request path.
* Add **JacksonModuleConfig** to *serialize* and *deserialize* the **TMForum enum types**.

**BugFixing**
* Replace **RestTemplate** for **RestClient**.

### <code>1.2.4</code> :calendar: 03/09/2025
**Improvements**
* Added `paymentRef` to the `appliedPayment` attribute of the CustomerBill.


### <code>1.2.3</code> :calendar: 29/07/2025
**Improvements**
* Added `amountDue` and `appliedPayment` attributes to the CustomerBill.
* Generate automatic `REST_APIs.md` file from **Swagger APIs** using the `generate-rest-apis` profile.


### <code>1.2.2</code> :calendar: 14/07/2025
**Improvements**
* Update of the `basePath` for building TMForum API URLs with or without **envoy** usage.
* Display `ENV VARs` in the Listener at beginning.


### <code>1.2.1</code> :calendar: 04/06/2025
**BugFixing**
* Set `server port = 8080` in the **application.yaml** for `Harbor`.


### <code>1.2.0</code> :calendar: 03/06/2025
**Improvements**
* Set of `[2.1.0, 2.2.0)` version of `Brokerage Utils`.
* Use **filter** features for retrieving the **AppliedCustomerBillingRate** with `isBilled = false` and `type = recurring` query string params (**Brokerage Utils** version `2.1.0`).
* Set paths to TMForum internal services.

**Feature**
* Add RelatedParty in the **AppliedCustomerBillingRate** object.


### <code>0.1.1</code> :calendar: 20/05/2025
**Improvements**
* Add **TMForumService** class to manage AppliedCustomerBillRate object.
* Verify **token** validity by using `ext` (expired) **claim** of JWT.
* Remove the `customerId` attribute from Payment payload to send to Payment Gateway.
* Add new `paymentMethodType` attribute in **EGPaymentResponse - Payout** class.
* Usage of *cron job task format* `0 30 */3 * * ?` (sec, min, hour, month, day of week). 

**Feature**
* Payment management of Payment Gateway response based on statuses `PROCESSED`, `FAILED`, `PENDING` in the **scheduling process**. 
* Payment management of Payment Gateway based on statuses `SUCCEEDED`, `FAILED` in the **notification process**. 


### <code>0.1.0</code> :calendar: 06/05/2025
**Improvements**
* Usage of `2.0.0` version of `Brokerage Utils`.
* Add new **env vars**: `VC_VERIFIER_TOKEN_URL`, `SCHEDULING_CRON_JOB_TASK`, and `VC_VERIFIER_EXTERNAL_DOMAIN`.

**BugFixing**
* Change EG Payload adding `External` prefix.
* Get `customerOrganizationId` and `productProviderExternalId` from **relatedParty** of the product. 


### <code>0.0.9</code> :calendar: 27/03/2025
**BugFixing**
* Set **kubernetes secret** (sealed-secret) properly **encoded** for `LEAR_CREDENTIAL_BASE64` and `PRIVATE_KEY_BASE64`.
* Use **lear-credential-machine** provided by Dome ticket in base64 format, and encode it. Use this encoded in the plain-secret.yaml (`LEAR_CREDENTIAL_BASE64`) to create sealed-secret with `kubeseal`. 
* Use **private-key** provided by crypto generator in hex format. Convert it from hex to Base64, and encode it. Use it in the plain-secret.yaml (`PRIVATE_KEY_BASE64`) to create sealed-secret with `kubeseal`. 


### <code>0.0.8</code> :calendar: 23/03/2025
**Feature**
* Create **kubernetes secret** (sealed-secret) and set `env var` to be used a run-time.


### <code>0.0.7</code> :calendar: 19/03/2025
**BugFixing**
* Create `M2MTokenService` class to build the **client_assertion** for retrieving token from VC Verifier.
* Updated PaymentScheduler service to retrieve the `paymentPreAuthorizationId` from the product's characteristics.

**Feature**
* Use of the `aggregate` feature before payment to group (aggregate) same ApplyCustomerBillRates by **EndDateTime**.


### <code>0.0.6</code> :calendar: 07/03/2025
**BugFixing**
* Update of the `PaymentStartNonInteractive` class.
* Read **EGPayment** object from `EG Payment Service`.


### <code>0.0.5</code> :calendar: 04/03/2025
**BugFixing**
* Usage of the `LinkedMultiValueMap()` for **application/x-www-form-urlencoded**.


### <code>0.0.4</code> :calendar: 03/03/2025
**BugFixing**
* Update **body** for the `getVCVerifierToken()` method.


### <code>0.0.3</code> :calendar: 27/02/2025
**Feature**
* Add `VC Verifier` API to get the **token** for API Payment.


### <code>0.0.2</code> :calendar: 25/02/2025
**Feature**
* Add EG API payment `/payment-start-non-interactive` (only for testing).


### <code>0.0.1</code> :calendar: 21/02/2025
**Feature**
* Add swagger UI for REST APIs.
* Add `StartupListener` listener to log (display) the current version of *Payment Scheduler* at startup.
* Usage of the `BILLING_PREFIX` in the `application.yaml` file.
* Add a POST API `/payment/start` (no payload need) to start scheduler **manually**.
* Usage of custom `ControllerExceptionHandler`.

**BugFixing**
* Add `validation` dependency.
* Set `org.apache.coyote.http11: ERROR` to avoid the `Error parsing HTTP request header`.
