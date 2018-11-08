# Data Structure:
 - All basic data is a Resource
 - All resource is of a type called  Resource Type
 - All resource has an id
 - All resource is identified by resourceType/id
 - Resource can be linked each other by a reference 
 - Link between resource are by ResourceType/id ( ref: ResourceType/id )
 - 

 - Conformance retrieve all supported resources and definitions
 - history retrieve all data sorted by update ( GET _history ) : A history of all changes: updates and
deletions, ordered by newest first
 - history/resourceType retrieve all data per resource (BINGO!)

@TODO: Grafana needs timeseries, data sorted by data. So history endpoint is the beginning!

" TIP ":

if _count has the value 0, this shall be treated the same as _summary=count: the server resturns a bundle that reports the total number of resources that match in Bundle.total, but with no entries, and no prev/next/last links. Note that the Bundle.total only include the total number of matching resources. It does not count extra resources such as OperationOutcome or included resources that may also be returned.

TIP : 

fhir.history

fhir.typeHistory

fhir.resourceHistory


# Resources:
 - http://hapi.fhir.org/
 - http://wiki.hl7.org/
 - https://smilecdr.com/docs/current/tutorial_and_tour/fhir_search_queries.html
 - https://www.slideshare.net/GrahameGrieve/introduction-to-fhir?next_slideshow=1
 - http://hl7.org/fhir/documentation.html
 - https://github.com/FHIR/documents/tree/master/presentations
 - https://stackoverflow.com/questions/46831237/is-there-an-easy-way-to-generate-sample-fhir-resources
 - http://hl7.org/fhir/search.html#count
 - https://github.com/FHIR/fhir.js
 - https://www.slideshare.net/ewoutkramer/hl7-fhir-for-developers