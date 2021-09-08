# Overview
The controller for the cohortView, stagingView, and searchFilter.
# Functions
* getCohorts: Returns all cohorts. Deprecated in favor of getFilteredCohorts.
* getFilteredCohorts: Returns cohorts dependent on the filter parameter. The filter parameter should be 'all', 'active', or 'inactive'. A cohort is active if the current date falls between the cohorts start and end dates inclusive.
* getAllAssociates: Returns all associates. Deprecated in favor of getAssociates.
* getCohortAssociates: Returns all associates belonging to a cohort determined by the cohortId parameter. Deprecated in favor of getAssociates.
* getStatusAssociates: Returns 10 associates with a status determined by stat. Deprecated in favor of getAssociates.
* getAssociates: Returns a list of associates to constitute one page of a paginated list of associates. The associates can be from a cohort if a cohortId is supplied. Associates can be filtered by several filters if a Filter object is supplied. The associates are ordered by sortingField.
* getVouchers: Returns a list of vouchers belonging to an associate.
* getAttempts: Returns a list of attempts belonging to an associate (all attempts that have a lookup to the associate's vouchers).
* getCertifications: Returns a list of attempts that count as a certification (certification and passed).
* getAssociateCount: Counts the total number of associates with the given criteria. Mostly used for pagination.

# Niche Details
* Filter inner class: Used to hold the filters sent in by the client side javascript. searchKey filters by a last name. statuses filters by associates' statuses. certs filters by associates' earned certifications.

# Known Bugs