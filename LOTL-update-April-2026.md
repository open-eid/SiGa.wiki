## Scheduled update of the EU LOTL signer certificates in April 2026

A new notice was scheduled for publication in the Official Journal of the European Union on **April 14, 2026**, updating
the set of signer certificates for LOTL and resetting pivot LOTL chain.

> [!CAUTION]
> SiGa users who have pivot LOTL mechanism enabled through DigiDoc4j configuration (enabled by default since SiGa `2.6.0` 
> if `digidoc4jProd` Spring profile is used) **need to add updated LOTL truststore and refer to it in the DigiDoc4j 
> configuration file**!
>
> Failure to update before **April 29, 2026**, will make it impossible to load the European
> LOTL and the trusted lists of the member states!

### How to update LOTL truststore if pivot mechanism is enabled

With pivot LOTL mechanism, only the initial set of LOTL signing certificates need to be trusted.
In order to update the truststore for the initial set of LOTL signing certificates, do as follows:

1. Find both currently valid and previous set of trusted EU LOTL signing certificate candidates.
    * The new set of LOTL signing certificates can be found from the annex of the
      [Information related to data on Member States’ trusted lists as notified under Commission Implementing Decision (EU) 2015/1505 as amended by Commission Implementing Decision (EU) 2025/2164](https://eur-lex.europa.eu/eli/C/2026/1944/oj).
    * The previous set of LOTL signing certificates can be found from the annex of the
      [Information related to data on Member States' trusted lists as notified under Commission Implementing Decision (EU) 2015/1505](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=uriserv:OJ.C_.2019.276.01.0001.01.ENG).
      These can be removed from the truststore after the transitional period is over.
2. Use [Java keytool](https://docs.oracle.com/en/java/javase/21/docs/specs/man/keytool.html)
   (or any other keystore editor of your choice) to generate a new truststore from all the certificates.
3. Use the newly generated truststore:
    * Create a copy of `digidoc4j.yaml` configuration file. The donor for this file shall be the exact DigiDoc4j version 
      used in your SiGa deployment. For example, SiGa `2.12.0` uses by default [DigiDoc4j 6.1.0](https://github.com/open-eid/digidoc4j/blob/public-6.1.0/digidoc4j/src/main/resources/digidoc4j.yaml).
    * Configure SiGa to use your copy of `digidoc4j.yaml` file via `siga.dd4j.configuration-location` parameter as 
      described [here](https://github.com/open-eid/SiGa#siga-dd4j-configuration).
    * In your copy of `digidoc4j.yaml`, override LOTL truststore path, password and type via 
      [configuration parameters LOTL_TRUSTSTORE_PATH, LOTL_TRUSTSTORE_PASSWORD and LOTL_TRUSTSTORE_TYPE](https://github.com/open-eid/digidoc4j/blob/public-6.1.0/digidoc4j/src/main/java/org/digidoc4j/Configuration.java#L143-L145).
