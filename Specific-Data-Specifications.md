# Family Preservations Services & Promoting First Relationships

Providers are required to submit a complete event history of all of the required event types (see list below). Providers should only submit event histories for referrals which have been assigned to them via the Network Administrator (e.g. Family Impact Network). No other restrictions should be placed on the provider's extract of data. 

## Specifications

* Extract Type Code for Filename: `fps_pfr`
* `id_case` - A unique integer value (generated from the child welfare system of record (e.g. FamLink)). 
* `id_referral` - A unique integer value (generated from the network administrator system of record (e.g. Agiloft)). 
* `tx_event_type` - One of the following event types

    * `Weekly Meeting`
    * `Initial Face-to-Face`
    * `Service Confirmation`
    * `Initial Contact`
    * `End of Service`

## Sample Extract

id_case | dt_event | tx_event_type
----|------|----
123 | 2017-09-02 | `Service Confirmation`
123 | 2017-09-03 | `Initial Contact`
123 | 2017-09-05 | `Initial Face-to-Face`
456 | 2017-09-08 | `Service Confirmation`
456 | 2017-09-04 | `Initial Contact`
456 | 2017-09-05 | `Initial Face-to-Face`
456 | 2017-09-05 | `Weekly Meeting`
456 | 2017-09-12 | `Weekly Meeting`
456 | 2017-09-12 | `End of Service`
789 | 2017-08-02 | `Service Confirmation`
789 | 2017-08-03 | `Initial Contact`

# Intensive Family Preservations Services

Forthcoming
