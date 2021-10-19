# Developer Guide

This page introduces anyone interested in contributing to the HIS-EMR-API through the applications
structure, data model, and other concepts to help you get started.

## Setting up a development environment

Setting up the application for development is covered in the
[deployment](Deployment%20guide#Setting%20up%20for%20development) page. Please go through that
first before proceeding. In addition to the requirements specified in the deployment guide, you
may find the following useful:

- [Rubocop](https://rubocop.org)
- [Solargraph](https://solargraph.org/)

The tools listed above provide linting and intellisense sense capabilities for most editors.
If you use [vscode](https://code.visualstudio.com/), the following extensions work with the
two tools listed above:

- [Ruby](https://marketplace.visualstudio.com/items?itemName=rebornix.Ruby)
- [Ruby solargraph](https://marketplace.visualstudio.com/items?itemName=castwide.solargraph)
- [ruby-rubocop](https://marketplace.visualstudio.com/items?itemName=misogi.ruby-rubocop)

[Postman](https://getpostman.com) is recommended for manually testing the API. A postman
collection containing endpoints and example requests is provided with the application. It
is located at `doc/src/index.json`; import this file into postman.

## man 7 hier

The following is the directory structure of HIS-EMR-API application (with some unused directories
ommited).

    .
    ├── app
    │   ├── controllers
    │   ├── exceptions
    │   ├── jobs
    │   ├── models
    │   ├── services
    │   └── utils
    ├── bin
    ├── config
    ├── db
    │   ├── data
    │   ├── initial_setup
    │   ├── migrate
    │   └── sql
    ├── doc
    ├── lib
    ├── log
    ├── public
    ├── spec
    ├── swagger
    └── vendor

The structure is that of a typical
[Ruby on Rails](https://guides.rubyonrails.org/getting_started.html) application with slight
additions. Under the app directory are the `exceptions`, `services`, and `utils` directories.

`app/exceptions` just contains various custom exceptions used through out the application.
For example, if we need to flag an error communicating with an external service, a custom
GatewayError exeption is raised. These exceptions can then be handled at the controller
level with an appropriate error that's reported to users. You might want to see
[app/controllers/concerns/exception_handler.rb](https://github.com/HISMalawi/BHT-EMR-API/blob/development/app/controllers/concerns/exception_handler.rb)
for how the exceptions are handled globally.

The `app/services` directory contains Plain Old Ruby Objects (POROs) and modules that make up
the business service layer of the application. Controllers are simply used as a glue layer
between the outside world and the service layer. Controllers get requests from users, process
them and forward them to the necessary service object/module to do its thing. The reasons for
this are best explained
[elsewhere](https://www.toptal.com/ruby-on-rails/rails-service-objects-tutorial) but from
our experience we find this approach eases unit testing and we don't have to think too much
about where to place a method in cases where the method cuts across multiple models.
In other words, service objects provide us a context for a given operation
(for example you will find everything to do with drug dispensations under a dispensation
service not models/drug_order, models/observation, nor models/patient).

`app/utils` contains various utility methods used across the entire project. These range from
basic date processing operations to helpers for concurrency. These methods do not carry
any domain logic, they could as well do in the /lib directory. The stuff from this
directory is usually `included` in service objects/modules.

Under `db` are the `data`, `initial_setup`, and `sql` directories. These contain various `*.sql`
files used to initialise the database. They were imported from the old ART application, most of
these files are not used but no one is yet to summon the courage to get rid of them.

`doc` is supposed to contain the project's documentation and the source files for the
documentation. `doc\src` contains a postman collection that can be loaded into postman.

Finally, `spec` contains the applications unit tests.

## Data model

The application is built on a data model inspired by
[OpenMRS](https://wiki.openmrs.org/display/docs/Data+Model). The model is quite large and
is divided into various domains serving different roles. We only make use of a subset of
these domains and have added ours to serve other requirements like stock management.
And within the domains that we use, we do not use everything OpenMRS offers and
where necessary we do extend the data model to fit our needs. This section details what
we use and how exactly we make use of it. Any changes that we have made are also
documented accordingly.

### Concepts

![Concepts data model](./images/concepts-data-model.png)

According to OpenMRS, "Concepts are defined and used to support strongly coded data throughout
the system." In short concepts provides names of various things. They may also define questions
and their answers (more on this in the Observations section).

Concepts comprise a number of entities but we make use of the following entities
only: `concept`, `concept_name`, and `concept_set`. A `concept` is also linked to
`concept_datatype` and `concept_class`. We mantain this structure but do not take advantage
of these additional entities.

`concept` is the unit that everything else refers to. Where ever a name is required,
a reference to a particular concept is made.

`concept_name` maps various names to a single concept, for example 'HIV' and
'Human Immunodeficiency Virus' are both names of the same concept (they name the same thing). 

`concept_set` is just a grouping of concepts under one name (another concept). For example 
you can group all Antiretroviral drugs under one concept. Thus if you need to retrieve
the concepts you can simply look up Antiretroviral drugs under `concept_set`.

### Encounter

[TODO]

### Observation

[TODO]

### Order

[TODO]

### Patient

[TODO]


### User

[TODO]

### Person

[TODO]

### Groups/Workflow

[TODO]

### Other

[TODO]

## More about services

[TODO]

## Versioning and releases

Releases are primarily made quarterly in line with the
[Department of HIV/AIDS](https://www.health.gov.mw/index.php/directorates/hiv-aids)
reporting timelines. In between quarters there may be additional releases
that mostly fix bugs with last major release.

A [CHANGELOG](https://github.com/HISMalawi/BHT-EMR-API/blob/development/CHANGELOG.md)
detailing all the changes between version is maintained. As a developer you
are expected to log all significant changes you make to this document. The
document contains information to guide you on how to go about making those
changes but you can also refer to
[keepachangelog.com](https://keepachangelog.com/en/1.0.0/). To make a release
the [CHANGELOG](https://github.com/HISMalawi/BHT-EMR-API/blob/development/CHANGELOG.md)
is updated with the new version then committed (with a message like
'New release v4.12.0'). An annotated tag is then made on that commit with
a summary of the changes on that tag.
