The physician teaming data has gone through three main iterations.

## DocGraph Hop Teaming Dataset

Data information is available [here](https://careset.com/docgraph-hop-teaming/).

Years available: 2014-2015


| Field | Description |
|--- | --- |
| **from_npi** | The provider seen first in sequence, coded by NPI |
| **to_npi** | The provider seen second in sequence, coded by NPI |
| **patient_count** | The total number of patients shared between the two providers over the entire time period (the time period is typically one year) |
| **transaction_count** | The count of times that a patient switched between the two providers, in the from-to direction.
| **average_day_wait** | The average amount of days it took for a HOP to occur. Which is the the time it took, in days, for a patient to switch to the second provider after having seen the first provider. |
| **std_day_wait** | The standard deviation of days it took for a HOP to occur. |

## Root NPI Graph

Years available: 2014-2016 (2016 is not free)

| **Field** | **Description** |
| --- | --- |
| **NPI_A | National Provider Identifier (NPI): One of the provider pair |
| **NPI_B** | National Provider Identifier (NPI): One of the provider pair |
| **patient_count** | count of unique beneficiaries that has seen provider A and provider B |

## Physician Shared Patient Patterns

Data information available [here](https://catalog.data.gov/dataset/physician-shared-patient-patterns)

Years available: 2009-2015

| **Field** | **Description** |
| --- | --- |
| **NPI Number1** | The provider seen first in sequence, coded by NPI |
| **NPI Number2** | The provider seen second in sequence, coded by NPI |
| **Pair Count** | The total number of patients shared between the two providers over the entire time period (the time period is typically one year) |
| **Bene Count** | The count of times that a patient switched between the two providers, in the from-to direction. |
| **Same Day Count** | ? |
