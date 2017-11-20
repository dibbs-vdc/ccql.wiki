The ``ccql`` application is a Hyrax-based application. This page is meant to be a starting point for understanding where ``ccql`` differs from a vanilla Hyrax-based application.

## What version of Hyrax are we using?
When we first started, Hyrax was on version 1.0.0.rc1. We've since upgraded to Hyrax 1.0.4. (We hope to upgrade to 2.0.0 soon.) 

## Useful links regarding Hyrax:
* The Hyrax Developer Knowledge Base - http://samvera.github.io

## General differences between ccql and a vanilla Hyrax-based application
* Added a registration process
* Added a new Vdc::Person, which inherits from ``ActiveFedora::Base``
* Generated a new work (``Vdc::Resource``), which has been mostly customized following the Hyrax documentation here: http://samvera.github.io/customize-metadata-generate-work-type.html
* Collections (aka 'Projects)

## Some relevant topics
