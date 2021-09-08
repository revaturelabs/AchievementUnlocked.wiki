# Overview

The CertificatesChartController class was designed to work with the certificatesChart LWC, and it implements Apex methods to query for required records.

# Methods

* public static Integer associatesWithCerts()
  * retrieve all associates who have earned at least one certificate
* public static Integer associatesWithoutCerts()
  * retrieve number of associates who have not earned any certification
* public static Integer associatesWithSpecificCert(String certType)
  *  retrieve all associates who have earned a specific certificate
* public static Integer associatesWithoutSpecificCert(String certType)
  * retrieve number of associates who have not earned a specific certification
* public static Integer associatesInCohortWithCerts(String cohortName)
  * retrieve all associates within a cohort who have earned at least one certificate
* public static Integer associatesInCohortWithoutCerts(String cohortName)
  * retrieve number of associates in a cohort who have not earned any certification
* public static Integer associatesInCohortWithSpecificCert(String cohortName, String certType)
  * retrieve the number of associates in a cohort who have earned a specific cert
* public static List<String> getCertTypes()
  * retrieve a list of all possible certificate types
* public static List<String> getCohortNames()
  * retrieve all cohort Name values
  * note: this method was designed for an earlier implementation of the certificatesChart LWC, it is no longer necessary at the moment
* public static String getCohortName(String id)
  * given cohort id, retrieve cohort name
  * note: this method was designed to compensate for changes in the certificatesChart LWC, it would be preferable to refactor the other methods to work with the cohort id rather than to continue using this method

# Associated Components
* certificatesChart

# Niche Details
* Presently the methods that query the records for numeric information use the cohort name to do this, in future iterations it would be preferable to query with the cohort Id directly

# Known Bugs
N/A