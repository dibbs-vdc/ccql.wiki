* https://github.com/dibbs-vdc/ccql/blob/v0.2/app/models/vdc/resource.rb

## Properties filled in the form

| Property | Predicate | Multiple? | Index as |
| -------- | --------- | --------- | -------- |
| vdc_creator | https://datacollaboratory.org/resource#creator | true | :stored_searchable, :facetable |
| genre | https://datacollaboratory.org/resource#genre | false | :stored_searchable, :facetable |
| abstract | https://datacollaboratory.org/resource#abstract | false | :stored_searchable, :facetable |
| funder | https://datacollaboratory.org/resource#funder | true | :stored_searchable, :facetable |
| research_problem | https://datacollaboratory.org/resource#researchProblem | false | :stored_searchable, :facetable |
| note | https://datacollaboratory.org/resource#note | true | :stored_searchable, :facetable |
| readme_abstract | https://datacollaboratory.org/resource#readmeAbstract | false | :stored_searchable |
| discipline | https://datacollaboratory.org/resource#discipline | true | :stored_searchable, :facetable |
| coverage_spatial | https://datacollaboratory.org/resource#coverageSpatial | true | :stored_searchable, :facetable |
| coverage_temporal | https://datacollaboratory.org/resource#coverageTemporal | true | :stored_searchable, :facetable |
| relation_uri | https://datacollaboratory.org/resource#relationUri | true | :stored_searchable |
| relation_type | https://datacollaboratory.org/resource#relationType | true | :stored_searchable |
| readme_file | https://datacollaboratory.org/resource#readmeFile | false | :stored_searchable |
  
## Properties that are system generated

| Property | Predicate | Multiple? | Index as |
| -------- | --------- | --------- | -------- |
| vdc_type | https://datacollaboratory.org/resource#vdcType | false | :stored_searchable, :facetable |
| identifier_system | https://datacollaboratory.org/resource#identifierSystem | false | :stored_searchable|
| identifier_doi | https://datacollaboratory.org/resource#identifierDoi | false | :stored_searchable, :facetable |
| vdc_title | https://datacollaboratory.org/resource#title | false | :stored_searchable, :facetable |
| extent | https://datacollaboratory.org/resource#extent | false | |
| format | https://datacollaboratory.org/resource#format | true | |

## Properties to be added or on-hold

| Property | Predicate | Multiple? | Index as |
| -------- | --------- | --------- | -------- |
| creation_date | https://datacollaboratory.org/resource#creationDate | true | |
| authoritative_name | https://datacollaboratory.org/person#authoritativeName | false | stored_searchable, :facetable |
| authoritative_name_uri | https://datacollaboratory.org/person#authoritativeNameUri | false | :stored_searchable, :facetable |

## Notes

* :title already exists as core metadata (default is multiple, which needs to be turned off in the form) http://samvera.github.io/customize-metadata-model.html#core-metadata The pre-existing title must exist, but we'll create an additional :vdc_title mapped to a different predicate in post-processing.
* :description (for abstract) already exists as basic metadata (default is multiple) However, I'm deleting it in favor of :abstract with our own predicate http://samvera.github.io/customize-metadata-model.html#basic-metadata
* :date_created (for creationDate) already exists as basic metadata http://samvera.github.io/customize-metadata-model.html#basic-metadata
* Why are some of these stored_searchable and/or facetable? The stored_searchable properties are for those that I thought might be searchable.  The facetable is for those properties that I may want to use for a faceted search. The metadata spreadsheet on Sakai has been updated since my initial implementation to hold information about what should be indexed in Solr. So, this should be revisited and revised based on that spreadsheet eventually.  We need to discuss further about which should be faceted fields, if any.