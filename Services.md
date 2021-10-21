# Services

This section continues from where the [Developer Guide](Developer%20guide#man_7_hier) left
on services. As introduced in that document, services make up the business service layer
of the application. A request comes in, a controller parses and validates the request then
hands over control to a service that does further processing. The service layer processes
the operation requested by the controller and returns either an object as the output or
raises an exception in case of an error. NOTE: Simple operations like give me all of
this entity can be handled at the controller level (it's just `Model.all` after all).
 
There are mainly two kinds of services you will run into within this application. The first
kind of service just provides methods for operations within a single sub-domain. We will
call these [Basic services](#Basic%20Services). These services are mostly wrappers for direct
CRUD operations on the data-layer. The other kind of service is one that acts as an
[Abstract Factory](https://en.wikipedia.org/wiki/Abstract_factory_pattern) for various
program specific subservices. The idea behind them is that we have one endpoint
for performing some operations that varies in implementation for different programs.
For example, we have a single endpoint for sourcing reports at
`GET programs/{program_id}/reports/report_name`. The controller gets this request, then
instantiates the `ReportService` with the `program_id` and calls the `#generate_report`
method on it. The ReportService internally uses a Factory to find the correct implementation
to call. For lack of a better name, we will call these
[Program Engine Loader Services](#Program%20Engine%20Loader%20Services). The following
sections provide details on how to go about implementing services.

## Basic Services

These are quite easy to implement and follow. They can be implemented as a class or a module.
A class is preferred where the service is holding some state for example a session date
(you don't have to manually pass the date to every method you call in that service). In
controllers, we usually add a wrapper method to abstract away creation of loading of these
services. Controllers shouldn't really care whether the service is a module or a class
and if you decide to change the service's implementation, you only have one place to
change.

```ruby

# /app/controllers/api/v1/foobar_controller.rb
class Api::V1::FoobarController < ApplicationController
  def index
    filters = params.permit(%i[fooname other_param])

    render json: foobar_service.search(filters)
  end
  
  private
  
  def foobar_service
    FoobarService.new(session_date)
  end
  
  def session_date
    params[:date]&.to_date || Date.today
  rescue Date::Error => e
    logger.error("Could not parse date `#{params[:date]}`: #{e}")
    raise InvalidParameterError, "Invalid date: #{params[:error]}"
  end
end

# /app/services/foobar_service.rb
class FoobarService
  def initialize(date = nil)
    @date ||= date
  end
  
  def search(params)
    # Do some crazy search operation
  end
end

```

## Program Engine Loader Services

As pointed out elsewhere, these services are just glorified
[Abstract Factories](https://en.wikipedia.org/wiki/Abstract_factory_pattern). Initially, they
were implemented for each feature, for example if you need a generic way of handling
reports among various programs then you would create a `ProgramReportsService`. Then for each
program, a handler (called an engine in this application) would be registered. The engine
loader thus would instantiate the correct engine when given a program. This approach
was preferred as the prevailing thought at the time was that it would make it easier
for anyone reading the code to follow what is going. Having the loaders guess the correct
engine to instantiate isn't difficult but it was feared that this may be too magical for most
people to follow. However the approach chosen led to a lot of code duplication among the
loaders. To simplify this process the `ProgramEngineLoader` was implemented, what this simply
does is: given a program and an engine name, it finds the correct engine in any program.
For example, if a controller is interested in ART's PatientEngine then it simply calls
the `ProgramEngineLoader` and specifies the ART Program and the name 'PatientEngine'.

```ruby

# Example: Fetch an ART patient visit summary using the loader
ProgramEngineLoader.load(Program.find_by_name('ART Program'), 'PatientsEngine')
                   .new
                   .patient_visit_summary(patient_id, Date.today)

```

### What's an Engine?

[TODO]

## Problems and possible way forward

[TODO]

