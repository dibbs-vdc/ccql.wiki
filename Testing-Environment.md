Setting up your testing environment

Disclaimer: This application is sorely lacking in terms of testing, and we're working on that.

Start the wolr wrapper

```
$ solr_wrapper -v --config config/solr_wrapper_test.yml --version=7.1.0
```

Start the fedora wrapper

```
$ fcrepo_wrapper -v --config config/fcrepo_wrapper_test.yml
```

Start the rails application in Test mode

```
$ RAILS_ENV=test rails server
```

Load Fixtures in Test DB

```
$ bundle exec rake db:fixtures:load RAILS_ENV=test                                                                                                                        
```

Run rspec

```
$ rspec --format doc
```
