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