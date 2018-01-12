## Using Prepend to Override Gem Classes

With [Hyrax 2.0.0](https://github.com/samvera/hyrax/releases/tag/v2.0.0), `prepend` has been highlighted as the method of choice for overriding controller behavior.  (In the past, controllers 'behaviors' were included as concerns.) For the VDC application as of the migration to Hyrax 2.0.0, see the `config/application.rb` to see which Hyrax gem classes are overridden: 

https://github.com/dibbs-vdc/ccql/blob/feature/59/hyrax-2-migration/config/application.rb#L27-L40 

Note that some non-controller classes have been prepended as well.

## Javascript Modifications
See the following issue for an example of how Javascript was overriden from the Hyrax Gem:

https://github.com/dibbs-vdc/ccql/issues/74

## Solr Indexing Modifications
See the following issue for an example of how Solr Indexing was modified for this project: 

https://github.com/dibbs-vdc/ccql/issues/37

## Collection/Project Modifications
* https://groups.google.com/forum/#!topic/samvera-tech/vTfea2JO3A8

## Changing routes
* https://groups.google.com/forum/#!topic/samvera-tech/GdcuuksA43c