These are the release notes for the DK Hostmaster WHOIS Service, they are added here to support the service specification to which they are related.

# PLANNED

## Release 5.1.0 of the WHOIS service
- Add display of registrar on registrar handled domains not yet activated [feature request #2096]
- Remove display of registrant information on domains where registrant ID not yet confirmed

# COMPLETED

## Release 5.0.1 of the WHOIS service
- This bug fix release addresses an issue with the registrant not being available for registrar managed domain names. Now queries for both registrant and registrar managed domain names behave the same

## Release 5.0.0 of the WHOIS service
- Introduces presentation of the registrar by name for domain names under registrar management, please see [the article on registrar management](https://www.dk-hostmaster.dk/en/managing-your-customers-domain-name). For technical details see [WHOIS Service Specification 4.0](https://github.com/DK-Hostmaster/whois-service-specification/tree/4.0#example-query-for-domain-name-information)
- Introduces presentation of domain names offered to a waiting list position. For technical details see [WHOIS Service Specification 4.0](https://github.com/DK-Hostmaster/whois-service-specification/tree/4.0#example-domain-name-query-for-domain-offered-to-waiting-list)
