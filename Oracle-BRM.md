# Abbreviation
**A**dvice **o**f **C**harge<br>
**A**dvice **o**f **P**romotion<br>
**B**illing and **R**evenue **M**anagement<br>
**C**all **D**etail **R**ecord<br>
**C**ommunication **S**ervice **P**rovider<br>
**C**onnection **M**anager<br>
**D**ata **M**anager<br>
**D**ay **O**f **M**onth<br>
**E**lastic **C**harging **E**ngine<br>
**F**acilities **M**odules<br>
**M**ultiple **S**ervices **C**redit **C**ontrol<br>
**P**ortal **O**bject **ID**<br>
**P**ricing **D**esign **C**enter<br>
**R**atable **U**sage **M**etrics
# Components
Account - record for every customer<br>
Billing - compiling charges in a customer's balance and create a bill<br>
Billing Care - used by accountant to record the payment, manage accounts<br>
CDR - files for offline / postpaid charging<br>
Charge offer - charges that determine the cost of a service<br>
Collections - overdue payments<br>
Connection Manager - receive connections from client applications, and run business logic<br>
Data Manager - translates BRM to SQL commands<br>
ECE - Usage Charging / Rating engine, sends data about the events through Rated Event Loader<br>
Event - online action<br>
flist - list of data that the opcode needs to carry out its function<br>
FM - libraries run by CM<br>
Objects - created from storable classes / template<br>
Offline Mediation Controller - mediation and normalization to prepare the call data for a rating<br>
Opcodes are packaged in FMs<br>
Package - one or more charge offers<br>
PDC - manage product offerings, <br>
POID - unique for object, can be linked<br>
Prepaid calls are handled by diameter gateway in ECE<br>
Product offerings - how you sell services to customers<br>
RUM - Units to measure and how to measure<br>
Server - subscription charging<br>
Usage requests - created when mediation client submits data to ECE<br>
Vertex Data Manager - tax calculations<br>
## Pricing
PDC - Charge Offers and Discount Offers, Bundles, Packages.
Pricing Center - Price lists, Deals, Plans.
# Configuration
## ECE
Customer Updater receive customer data from BRM<br>
Pricing Updater receive pricing data from PDC<br>
## PDC
Set up JMS queue to publish pricing data
# Constraints
Pricing Center - can be used with pipeline manager, cannot be used with ECE<br>
Recurring charges - applied by Billing Utilities and not ECE<br>
# Object - Fields
|Object|Fields|
|:---|:---|
|/account|PIN_FLD_CURRENCY, PIN_FLD_NAME, PIN_FLD_STATUS, PIN_FLD_BAL_GRP_OBJ|
|/balance_group||
|/bill||
|/billinfo|PIN_FLD_ACTG_CYCLE_DOM|
|/service||
# Opcode
PCM_OP_CUST_CREATE_CUSTOMER - to create an account<br>
PCM_OP_CUST_POL_VALID_NAMEINFO - to validate the customer's name<br>
PCM_OP_CUST_POL_VALID_PASSWD - to validate a password<br>
PCM_OP_CUST_SET_NAMEINFO - to updates the customer's name<br>
PCM_OP_CUST_SET_PASSWD - to update a password
# Trivia
Provides an end-to-end revenue management system for CSP, configure product offerings, create customer accounts, charge for service usage, collect and analyze revenue, and manage customer relationships<br>
Suite contains BRM, ECE, PDC, Billing Care, and Business Operations Center<br>
Client applications - Billing Care, Customer Center, Pricing Center, PDC<br>
Server - Connection manager, Data Manager, Data<br>
One /bill object created for each /billinfo object
# Types
Charging - Usage, Subscription<br>
Normalization - remove duplicates, assembling multiple records<br>
Opcodes - standard, policy (can be edited)<br>
Recurring charge - forward, arrears, forward arrears<br>
RUM - Duration, Occurrence, Volume
# Utility
pin_bill_accts - find accounts that needs to be billed and create bills
# Workflow
Mediation --> Charging --> Billing --> Payments<br>
Opcodes create Objects<br>
Capture --> Rate by ECE --> Record in Database #for Charging<br>
Package has service. Service has bundle. Bundle has offer.