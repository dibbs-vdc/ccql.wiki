The ``ccql`` application is a Hyrax-based application. This page is meant to be a starting point for understanding where ``ccql`` differs from a vanilla Hyrax-based application.

For more documentation specific to this project, ask Ron Jantz or Grace Agnew for access on [Sakai](https://sakai.rutgers.edu/portal).

## What version of Hyrax are we using?
When we first started, Hyrax was on version 1.0.0.rc1. We're currently using Hyrax 2.0.0.

## Useful links regarding Hyrax and ActiveFedora:
* [Hyrax Developer Knowledge Base](http://samvera.github.io)
* [Hyrax Ruby Gem Github repository](https://github.com/samvera/hyrax)
* [ActiveFedora Ruby Gem Github repository](https://github.com/samvera/active_fedora)

## General differences between ccql and a vanilla Hyrax-based application
* Added a registration process - [Devise and User-related Modifications](https://github.com/dibbs-vdc/ccql/wiki/Devise-and-User-related-Modifications)
* Added the ability to [store Person information in Fedora](https://github.com/dibbs-vdc/ccql/wiki/Storing-Person-Information-via-Vdc::Person-Objects) for each of the registered users
* Generated a new work - [Vdc::Resource Objects](https://github.com/dibbs-vdc/ccql/wiki/Vdc::Resource-Objects)
* [Customized Collections (aka Projects)](https://github.com/dibbs-vdc/ccql/wiki/Customizing-Collections-(AKA-Projects))

## Some relevant topics
* [Overriding Hyrax Gem Functionality](https://github.com/dibbs-vdc/ccql/wiki/Overriding-Hyrax-Gem-Functionality-(Ruby-objects-and-Javascript))
* [Tips for customizing Solr Indexing and Search](https://github.com/dibbs-vdc/ccql/wiki/Customizing-Solr-Indexing-and-Search)
* [Content-negation for works and people (.ttl, .json, .jsonld)](https://github.com/dibbs-vdc/ccql/wiki/Content-Negotiation-for-Works-and-People-(.ttl,-.jsonld,-.json))
* [Setting Up Your Testing Environment](https://github.com/dibbs-vdc/ccql/wiki/Testing-Environment)
* [Rake Tasks for Massaging Fedora Data](https://github.com/dibbs-vdc/ccql/wiki/Rake-Tasks-for-Massaging-Fedora-Data)
* [Giving Users Custom Abilities](https://github.com/dibbs-vdc/ccql/wiki/Giving-Users-Custom-Abilities)
* [Admin Functionality](https://github.com/dibbs-vdc/ccql/wiki/Admin-Functionality)