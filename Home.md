# Welcome to the open-dsd-notifications wiki!

This wiki will help explain what some of the fields and development terms mean, as accessed from the Open DSD (Development Services Department) API.

Open DSD provides information from DSD's internal Project Tracking System (PTS) (also referred to internally as "El Nino") to the public.  The information is presented through a [portal](http://www.sandiego.gov/development-services/opendsd/) on DSD's website as well as through API's.

There are three sets of data offered by Open DSD:

1. Code Enforcement
2. Ministerial Approvals
3. Discretionary Approvals

##Code Enforcement
Code Enforcement cases are requests for the City to investigate potential violations of the City's Municipal Code.

The following information is provided from the Open DSD API:

* **SouthWestLatitude** means XXXX and example of this is XXXX.  
* **SouthWestLongitude** means XXXX and example of this is XXXX.  
* **NorthEastLatitude** means XXXX and example of this is XXXX.  
* **NorthEastLongitude** means XXXX and example of this is XXXX.  
* **SearchType** means XXXX and example of this is XXXX.  
* **RowNum**  means XXXX and example of this is XXXX.  
* **CaseId**  means Code Enforcement Case Number and example of this is "90417".  
* **CaseDepiction**  means XXXX and example of this is "1".  
* **Description**  means a description of the code enforcement case and example of this is "STRUCTURAL/RES - TRANS TO I4G 3/21/07 [Addr: 3051 IVY ST APN: 539-161-08 Owner: GRAY, ROBERT M]".  
* **OpenDate** means the date the case was opened and example of this is "2002-04-25T00:00:00".  
* **CloseDate** means the date the case was closed.  If under investigation, the case is not closed and is "null".  
* **StreetAddress**  means the address of the code enforcement case and example of this is "3051 IVY ST ".  
* **SortableStreetAddress**  means a different version of the street address, placing the street name first and the street number second and example of this is "IVY ST 0000003051".  
* **APN**  means Assessors Parcel Number (APN) and is a number assigned by the County of San Diego to identify a parcel for tax payment purposes.  APN's can change if parcels are split, or otherwise modified.  And example of this data is "539-161-08-00".  
* **MapReference**  means the Thomas Bros. sheet number and grid number and example of this is "1289-E1".  
* **Longitude**  means the longitude of the code enforcement case and example of this is "-117.128457".  
* **Latitude** means the latitude of the code enforcement case and an example of this is "32.72832".  