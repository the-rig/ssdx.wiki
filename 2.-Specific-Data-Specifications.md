# Family Preservations Services & Promoting First Relationships

* Providers are required to submit a complete event history of all of the required event types (see list below) on a monthly or more frequent basis. 

* Providers should only submit event histories for referrals which have been assigned to them via the Network Administrator (e.g. Family Impact Network). No other restrictions (including date restrictions) should be placed on the provider's extract of data. POC will deduplicate data that has been submitted previously by the provider. 

## Specifications

* Extract Type Code for Filename: `fps_pfr`
* `id_case` - A unique integer value for the family or child welfare case (generated from the child welfare system of record (e.g. FamLink)). 
* `id_referral` - A unique integer value for the referral (generated from the network administrator system of record (e.g. Agiloft)). 
* `dt_event` - The date of the event being recorded (see below). The date should be formatted according to ISO 8601 specifications (YYYY-MM-DD or YYYYMMDD), where YYYY indicates the 4-digit integer year, MM indiates the 2-digit integer month, and DD indicates the 2-digit integer day. For example, September 26, 2017 would be represented by 20170926 (YYYYMMDD format) or 2017-09-26 (YYYY-MM-DD format). The YYYYMMDD format is preferred, but either format is acceptable. 
* `tx_event_type` - One of the following event types

    * `Weekly Meeting`
    * `Initial Face-to-Face`
    * `Service Confirmation`
    * `Initial Contact`
    * `End of Service`

## Sample Extract Format

| id_referral | id_case | dt_event | tx_event_type   |
|-------------|---------|----------|------------------------|
| 123         | 4444    | 20170902 | `Service Confirmation` |
| 123         | 4444    | 20170903 | `Initial Contact`      |
| 123         | 4444    | 20170905 | `Initial Face-to-Face` |
| 456         | 7777    | 20170908 | `Service Confirmation` |
| 456         | 7777    | 20170909 | `Initial Contact`      |
| 456         | 7777    | 20170910 | `Initial Face-to-Face` |
| 456         | 7777    | 20170917 | `Weekly Meeting`       |
| 456         | 7777    | 20170924 | `Weekly Meeting`       |
| 456         | 7777    | 20170925 | `End of Service`       |
| 789         | 1010    | 20170802 | `Service Confirmation` |
| 789         | 1010    | 20170803 | `Initial Contact`      |

# Intensive Family Preservations Services

Forthcoming
