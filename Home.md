# DK Hostmaster WHOIS Service Wiki

## Release Notes
These are the release notes for the Punktum dk WHOIS Service. The service specification can be found here: https://github.com/Punktum-dk/whois-service-specification

## Whois Service Version 6.1.0
### Release Date: 03-11-2025
### Disclosure of registrant email data in accordance with the NIS2 Directive
Email addresses for companies, organizations, and public entity registrants will be made publicly available if they meet the following criteria:

1. Danish Registrants (Based on CVR Data)
Email addresses will be public for Danish registrants who are listed in and locked to the Central Business Register (CVR), unless they are categorized as one of the following:
- Sole Proprietorship (Enkeltmandsvirksomhed)
- Deceased Estate (Dødsbo)
- Personally Owned Small Business (Personligt ejet mindre virksomhed)
- Bankruptcy estate under trustee administration (Konkursbo under kuratorbehandling) 

2. Non-Danish Registrants
Email addresses will be public for Non-Danish registrants with a registered VAT number, excluding those classified as a Sole Proprietorship (Enkeltmandsvirksomhed).

###Email Display Rules
- Email addresses for all other entities will remain hidden as a precautionary measure.
- For the registrants whose email is made public (as defined in Criteria 1 and 2), the secondary email address specified in the user account will be displayed by default.
- If no secondary email is provided, the primary email address will be shown instead.

## Whois Service Version 6.0.0
### Release Date: 30-07-2025
### Features
* Upgrade service to new codebase and infrastructure.

## Whois Service Version 5.4.0
### Release Date: 30-04-2024
### Features
* Remove display of registrant information on re-suspended domains. 

### Whois Service Version 5.3.0
Release date: Februar 7, 2024

* Feature Request #2149: Change DNSSEC status display in WHOIS
As Punktum dk no longer supports registrant deactivation of DNSSEC on their domains via our self-service portal, the requirement to display granular status text is no longer relevant. 

All of the following status text will be replaced with "Unsigned delegation": 

- Unsigned delegation, DNSSEC disabled, no records  
- Unsigned delegation, DNSSEC disabled, keys unpublished  
- Unsigned delegation, DNSSEC disabled  
- Unsigned delegation, no records  
- Unsigned delegation, DNSSEC enabled, keys unpublished 

### Whois Service Version 5.2.0
Release date: November 29, 2023

* Remove display of registrant information on suspended domains.

### Whois Service Version 5.1.0
Release date: November 29, 2023

* Add display of registrar on registrar handled domains not yet activated [feature request #2096]
* Remove display of registrant information on domains where registrant ID is not yet confirmed.

### Whois Service Version 5.0.2
Release date: March 21, 2022

* Performance bug fix and optimizations.

### Whois Service Version 5.0.1
Release date: September 27, 2021

* This bug fix release addresses an issue with the registrant not being available for registrar managed domain names. Now queries for both registrant and registrar managed domain names behave the same.

### Whois Service Verion 5.0.0
Release date: September 19, 2021

* Introduces presentation of the registrar by name for domain names under registrar management, please see [the article on registrar management](https://www.dk-hostmaster.dk/en/managing-your-customers-domain-name). For technical details see [WHOIS Service Specification 4.0](https://github.com/DK-Hostmaster/whois-service-specification/tree/4.0#example-query-for-domain-name-information)
* Introduces presentation of domain names offered to a waiting list position. For technical details see [WHOIS Service Specification 4.0](https://github.com/DK-Hostmaster/whois-service-specification/tree/4.0#example-domain-name-query-for-domain-offered-to-waiting-list)
