# HIS-EMR-API

This is a web service that provides a [REST](https://en.wikipedia.org/wiki/Representational_state_transfer) API for managing Electronic Medical Records (EMR). It can be used to build various Electronic Medical Records Systems (EMRS) such as [HIS-Core](https://github.com/HISMalawi/BHT-Core) and [e-Mastercard](github.com/EGPAFMalawiHIS/e-Mastercard).

## Why does the HIS-EMR-API exist?

Historically, a lot of EMRS development in Malawi was done by [Baobab Health Trust](https://github.com/BaobabHealthTrust). The majority of the applications were built as a single monolith that duplicated a lot of functionality. All applications were built on a similar data model that's largely based off [OpenMRS](https://wiki.openmrs.org) hence a lot of the business service and data persistence layers of the applications were very similar. This was what caused a lot of duplicated code that was across these applications. This setup was very problematic in terms of maintenance.

Besides the duplication of code mentioned above, another problem that existed was sharing of patient data. Most EMRS that were being built to some degree had some tight data dependencies with each other. For the example, the [ANC](https://github.com/BaobabHealthTrust/ANC) application
depended on [BART](https://github.com/BaobabHealthTrust/Bart) for patient registrations. In essence, every application was required to expose an API to meet the different requirements of the other applications that were integrating with it.

The combination of the factors above prompted the development the EMR-API that consolidated most of the business service and all of data persistence needs of all the EMRS.
