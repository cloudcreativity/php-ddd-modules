# Change Log

All notable changes to this project will be documented in this file. This project adheres to
[Semantic Versioning](http://semver.org/) and [this changelog format](http://keepachangelog.com/).

## Unreleased

## [7.0.2] - 2026-12-02

### Added

- CI now runs PHP 8.6 tests.

### Fixed

- Type-hint generator key as `int` for lazy lists.

## [7.0.1] - 2026-11-19

### Added

- `FakeUnitOfWork` now has an `executions` property, counting the number of times its `execute()` method has been
  called.
- New `AfterCommitFailure` interface, implemented by the `AfterCommitCallbacksFailed` exception. Calling code can catch
  this interface to know that the unit of work committed, but one or more after commit callbacks failed. Its
  `exceptions()` method returns the exceptions thrown by the after commit callbacks.

### Changed

- `UnitOfWorkManager` now throws an `AfterCommitCallbacksFailed` exception if any after commit callback fails,
  including when only one fails. Previously a single failure was rethrown as-is, which meant calling code could not
  distinguish it from a unit of work that failed and did not commit. The original exception is available via the
  `exceptions()` method, and is the previous exception.

- `FakeUnitOfWork` now records which execution each entry in its `sequence` belongs to, in the format
  `execute:<execution>/<event>:<attempt>`, e.g. `execute:2/commit:1`. Previously entries were in the format
  `<event>:<attempt>`, e.g. `commit:1`. As the unit of work manager handles re-attempts itself by executing the unit of
  work once per attempt, this makes it possible to distinguish each attempt made by the manager. Tests that assert the
  sequence will need updating to the new format.

### Fixed

- [#48](https://github.com/cloudcreativity/php-ddd-modules/issues/48) `UnitOfWorkManager` now allows an after commit
  callback to start (and commit) a new unit of work, e.g. by dispatching a command that executes in a unit of work.
  Previously this threw an exception, as the manager still considered the committed unit of work to be active. After
  commit callbacks are now executed as a single FIFO queue: the after commit callbacks of a unit of work started this
  way are added to the end of the queue, and are executed after the callback that started it has returned. Starting a
  unit of work while another is executing (i.e. before it has committed) is still not allowed.
- `UnitOfWorkManager` now throws with the message "Cannot queue a before commit callback when not executing a unit of
  work." if an after commit callback registers a before commit callback outside of a new unit of work. Previously the
  message stated that the unit of work had been committed.

## [7.0.0] - 2026-11-16

### Added

- **BREAKING** The `UnitOfWork` port now has `active()` and `inactive()` methods, to determine whether a unit of work
  is currently in progress. Implementations of this interface must add these methods. The `FakeUnitOfWork` implements
  them, and now throws if `execute()` is called while it is already active.

### Removed

- **BREAKING** Removed the deprecated `Contracts\Bus\CommandQueuer` interface. Use `Contracts\Messaging\CommandQueuer`
  instead.

## [6.1.2] - 2026-11-14

### Added

- New `AfterCommitCallbacksFailed` exception, thrown by the unit of work manager when more than one after commit
  callback fails.

### Fixed

- [#46](https://github.com/cloudcreativity/php-ddd-modules/issues/46) `UnitOfWorkManager` no longer re-attempts the unit
  of work when an after commit callback throws, as the unit of work has already been committed. A failing after commit
  callback also no longer prevents the remaining after commit callbacks from being executed. If one callback fails its
  exception is thrown; if more than one fails, an `AfterCommitCallbacksFailed` exception is thrown.

## [6.1.1] - 2026-11-14

### Fixed

- `EnqueuerContainer::bind()` now throws an `InfrastructureException` when given a string binding without a PSR
  container, instead of failing later when the enqueuer is resolved.
- `KeyedSetOfErrors::put()` and `merge()` now sort keys case-insensitively, matching the constructor.
- `Meta::merge()` no longer renumbers numeric string keys.
- `Error` now accepts a message of `'0'` and no longer converts a key of `'0'` to `null`.
- The `ContractException` thrown by `UuidV4` and `UuidV7` when given a lazy UUID of the wrong version now has a message.
- `FakeExceptionReporter` now rethrows when more exceptions have already been reported than expected, e.g. when
  `none()` is called after an exception was reported.
- `FakeLogger::messages()` no longer drops a message of `'0'`.
- `LogPushedToQueue` now implements the `QueueMiddleware` interface, instead of `CommandMiddleware`. Its `__invoke()`
  method now has a `void` return type, matching the queue middleware contract.
- `FakeContainer` now allows the built-in exception reporter, logger and unit of work services to be overridden via
  `bind()` or `instance()`. Its `has()` method also no longer resolves the binding to check if it exists.

## [6.1.0] - 2026-11-14

### Added

- New `IsEntityWithTypedId` trait for use on entities that strictly type their id.

## [6.0.1] - 2026-06-13

### Fixed

- Placed the `CommandQueuer` interface in the `Messaging` namespace. As it simply represents a way of sending a message
  in a non-blocking way, it should have been in the messaging namespace. The previous interface (in the `Bus` namespace)
  is kept for backwards-compatibility. It now extends the correct interface and is marked as deprecated.

### Deprecated

- The incorrect `Contracts\Bus\CommandQueuer` interface is deprecated and will be removed in 7.0. Use the interface in
  the `Contracts\Messaging` namespace instead.

## [6.0.0] - 2026-05-08

### Added

- The `Uuid` interface now has a `compareTo()` method for sorting UUIDs.
- Bus and infrastructure implementations now allow a PSR container to be injected and wiring (e.g. middleware, handlers,
  etc.) to be defined via PHP attributes. This is backwards compatible, but is now the recommended way to boostrap a
  module as it is far simpler. The documentation has been updated to reflect this new approach.

### Changed

- **BREAKING**: There has been a final restructuring of the package; with the main change being bus classes are now in
  their own `Bus` namespace. Refer to the upgrade guide in the documentation for details.
- All classes are now either `final` or `abstract`. This should not impact implementations, as you should be extending
  classes that are now `abstract` to implement your module interfaces. E.g. your specific command bus interface for a
  module.

### Removed

- Dropped support for PHP 8.2 and 8.3. The minimum supported version is now PHP 8.4.
- Removed the deprecated `contains()` method from the `ListOfErrors` interface. Use `any()` instead.
- The `first()` method on the `ListOfErrors` interface no longer accepts arguments. Use `find()` instead.

## [5.2.0] - 2026-01-05

### Added

- New domain event dispatcher features:
    - Can now use a PSR container for the domain event dispatcher to resolve both handlers and middleware. Inject the
      service container via the first constructor argument. This works for all three domain event dispatchers.
    - Domain events can now be mapped to handlers on a domain event dispatcher class via the `ListonTo` attribute.
    - Middleware can now be added to a domain event dispatcher via the `Through` attribute.
- The unit of work domain event dispatcher will now log debug messages when deferring and executing listeners. To enable
  this, inject an optional logger instance via the constructor.

## [5.1.0] - 2026-01-01

### Added

- New command bus features:
    - Can now use a PSR container for the command bus to resolve both handlers and middleware. Inject the service
      container via the first constructor argument.
    - Commands can now be mapped to handlers on a command bus class via the `WithCommand` attribute.
    - Middleware can now be added to a command bus via the `Through` attribute.
- New query bus features:
    - Can now use a PSR container for the query bus to resolve both handlers and middleware. Inject the service
      container via the first constructor argument.
    - Queries can now be mapped to handlers on a query bus class via the `WithQuery` attribute.
    - Middleware can now be added to a query bus via the `Through` attribute.
- New inbound event bus features:
    - Can now use a PSR container for the inbound event bus to resolve both handlers and middleware. Inject the service
      container via the first constructor argument.
    - Integration events can now be mapped to handlers on an inbound event bus class via the `WithEvent` attribute.
    - The default handler can be set on the inbound event bus via the `WithDefault` attribute.
    - Middleware can now be added to an inbound event bus via the `Through` attribute.
- New outbound event bus features, when using the component publisher:
    - Can now use a PSR container for the outbound event bus to resolve both publishers and middleware. Inject the
      service container via the constructor.
    - Integration events can now be mapped to publishers on a publisher handler container class via the `Publishes`
      attribute.
    - The default publisher can be set on the outbound event publisher via the `DefaultPublisher` attribute.
    - Middleware can now be added to an outbound event publisher via the `Through` attribute.
- New queue features, when using the component queue:
    - Can now use a PSR container for the queue to resolve both enqueuers and middleware. Inject the service container
      via the constructor.
    - Commands can now be mapped to enqueuers on a publisher handler container class via the `Queues` attribute.
    - The default enqueuer can be set on the outbound event publisher via the `DefaultEnqueuer` attribute.
    - Middleware can now be added to the queue via the `Through` attribute.
- In the Application layer, the `QueryHandlerContainer`, `CommandHandlerContainer` and `EventHandlerContainer` classes
  can now fall back to resolving handlers from a PSR service container. Inject the service container via their
  constructors.
- In the Infrastructure layer, the `PublisherHandlerContainer` and `EnqueuerContainer` can now fall back to resolving
  handlers/enqueuers from a PSR service container. Inject the service container via the constructor.
- The outbound event bus `ClosurePublisher` and the `ClosureQueue` classes now both accept a PSR container for their
  middleware. Additionally, middleware can be set on instances of closure publishers via the `Through` attribute.
- The pipeline `PipeContainer` class can now fall back to resolving pipes from a PSR service container. Inject the
  service container via the pipe container's only constructor argument.
- The `FakeUnitOfWork` class now has integer properties for the number of attempts, commits and rollbacks.
- New `FakeContainer` class for faking a PSR container in tests.
- Added `UuidV4` and `UuidV7` identifiers, for use by implementations that need to enforce use of specific UUID
  versions.

## [5.0.0] - 2025-12-09

### Added

- PHP 8.5 is now supported, without any changes required.

## [5.0.0-rc.4] - 2025-10-29

### Added

- The following fake classes now all implement array access to access captured items by index, plus can now be iterated
  over:
    - `Testing\FakeDomainEventDispatcher`
    - `Testing\FakeExceptionReporter`
    - `Testing\FakeOutboundEventPublisher`
    - `Testing\FakeQueue`

## [5.0.0-rc.3] - 2025-10-14

### Added

- **BREAKING** Command and query validators can now return early on the first validation failure, by marking the
  validator with the `stopOnFirstFailure()` method. This is technically a breaking change as the method was added to the
  validator interface; however, if you are using the `Validator` class provided by this package, it now implements this
  method.
- Middleware that extend `ValidateCommand` and `ValidateQuery` can mark themselves as stopping on the first failure by
  implementing the `Bail` interface, or overloading the `stopOnFirstFailure()` method to return `true`.

## [5.0.0-rc.2] - 2025-10-14

### Added

- Added a static `tryFrom()` method to the `IntegerId`, `StringId` and `Uuid` identifier classes. This method
  returns `null` if the value provided cannot be cast to the identifier type.
- The static `from()` method on all the identifier classes now accepts `null` but throws in this scenario. This allows
  it to be used where the value you are casting is possibly null.
- New methods on the `ListOfErrors` interface:
    - `find()` to find the first matching error.
    - `sole()` to get the first error, but only if exactly one error exists.
    - `any()` to determine if any of the errors match.
    - `every()` to determine if every error matches.
    - `filter()` to get a new list containing only matching errors.
- The `FailedResultException` now has a message when the result has an error code but no error message.
- The `FakeExceptionReporter` now has `none()` and `expect()` helper methods, to prevent exceptions from being swallowed
  in tests.
- **BREAKING**: Changes to the result interface to support the following features. Although technically breaking, this
  will not affect the majority of implementations are the concrete result class provided by this package has been
  updated.
    - Can now pass a default value to the `Result::error()` method. This default value can either be a string or a
      closure that receives the error code. (Errors always have codes if they do not have messages.)
    - Added `Result::code()` method to get the first error code in the result's errors.

### Deprecated

- The `ListOfErrors::contains()` method is deprecated and will be removed in 6.0. Use the new `any()` method instead.
- Calling the `ListOfErrors::first()` method with arguments is deprecated and will be removed in 6.0. Use the new
  `find()` method instead.

## [5.0.0-rc.1] - 2025-10-09

### Added

- **BREAKING**: The `Identifier` interface now has an `any()` method that returns `true` if any of the given identifiers
  match the identifier. If you have implemented any custom identifiers, you can add the `IsIdentifier` trait to
  implement this new method.
- **BREAKING**: Add `message()` and `messages()` helper methods to the `ErrorList` interface. Although technically
  breaking, this will not affect most implementations as the concrete error list class provided this package has been
  updated.

## [4.1.0] - 2025-10-03

### Added

- Log context for objects that have date time properties will now convert those properties to strings.
- Log context for objects that have date time zones will now convert the time zone to its name.

## [4.0.0] - 2025-09-12

### Added

- **BREAKING**: Added `code()` method to the `ListOfErrors` interface. This returns the first error code in the list, or
  `null` if there are no error codes.

### Changed

- **BREAKING**: The constructor argument order for the `Error` class has changed. The new order is `code`, `message`,
  `key`. Previously it was `key`, `message`, `code` because code was added later. However, in most instances `code` is
  the most important property as it is used to programmatically detect specific error scenarios. This hopefully will not
  be breaking, as the docs specified that named arguments should be used when constructing error objects.
- **BREAKING** The error and error list interfaces now accept `UnitEnum` instead of `BackedEnum` for error codes.
  Although technically breaking, this will only affect your implementation if you have implemented these interfaces. All
  concrete classes provided by this package have been updated.
- **BREAKING**: The key of an error can now be an enum - previously only strings were accepted. This is only breaking if
  you have implemented the interface yourself.
- Updated `KeyedSetOfErrors` to handle error keys now being strings or enums.
- **BREAKING**: The `Guid::make()` method will now convert a string that is a UUID to a UUID GUID. Previously it would
  use a string id.
- **BREAKING**: Updated the `GuidTypeMap` class so that it now supports enum aliases, enum types, and UUID identifiers.
  This means the `type()` method now returns a string or enum, whereas previously it returned just a string.
- Object log context now casts Ramsey UUIDs and enums to strings.

### Removed

- Package no longer supports PHP 8.1. The minimum supported version is now PHP 8.2.
- **BREAKING**: Removed the `Guid::type()` method - use `enum_value($guid->type)` or `enum_string($guid->type)` instead.
- Removed the following classes that were deprecated in 3.4:
    - `LazyListOfGuids`
    - `LazyListOfIdentifiers`
    - `LazyListOfIntegerIds`
    - `LazyListOfStringIds`
    - `LazyListOfUuids`
    - `ListOfIdentifiers`

## [3.4.0] - 2025-09-09

### Deprecated

- All identifier list classes are deprecated and will be removed in 4.0. These were not documented and are being removed
  as they contain very limited functionality. Implementations can ship their own identifier list classes depending on
  their unique needs. The classes deprecated are:
    - `LazyListOfGuids`
    - `LazyListOfIdentifiers`
    - `LazyListOfIntegerIds`
    - `LazyListOfStringIds`
    - `LazyListOfUuids`
    - `ListOfIdentifiers`

## [3.3.1] - 2025-08-10

### Fixed

- Ensure that the `Result` class uses `@template-covariant` for its result value. This now matches the result interface,
  which already used template covariant.

## [3.3.0] - 2025-05-24

### Added

- New `enum_value` and `enum_string` helper functions for getting a scalar or string value from an enum.
- The `Guid::fromUuid()` method now also accepts a `Uuid` object, so that it can be used to create a GUID from a UUID
  identifier. Previously it required a Ramsey UUID object.

## [3.2.0] - 2025-04-19

### Added

- New `ApplicationException` for errors originating from the application layer.
- Can now pass a closure to the `Contracts::assert()` method for the message. The closure is only invoked if the
  precondition fails.

### Fixed

- Make the `id` property on the `IsEntity` trait readonly. This is considered non-breaking because the `IsEntity` trait
  is expected to be used on an entity that always has an identifier, so the id should be set via the constructor. This
  fixes a bug where the trait could not be used on a readonly class.

## [3.1.0] - 2025-02-15

### Added

- Can now provide an enum as the type of the GUID identifier.
- Can now provide multiple types when checking if a GUID is of a type - the `Guid::isType()` method. It returns `true`
  if *any* of the provided types match the type of the GUID.
- The `LazyListOfGuids` iterator now has an `only()` method. This can be provided a list of types, and the iterator will
  yield only GUIDs with a matching type.

## [3.0.0] - 2025-01-29

### Added

- The `Uuid` class now has a static `tryFrom()` method. This will return `null` if the value provided cannot be cast to
  a UUID identifier.
- New `PsrLogExceptionReporter` provides a default exception reporter implementation that logs the exception as an
  error.
- Updated doc block for `Contracts::assert()` to add PHPStan assertion that the precondition is `true` if the method
  call does not throw.
- The following fake classes are now countable, with the count representing the number of items they have captured:
    - `Testing\FakeDomainEventDispatcher`
    - `Testing\FakeExceptionReporter`
    - `Testing\FakeOutboundEventPublisher`
    - `Testing\FakeQueue`
- New `ContextFactory` interface for converting messages and result objects to log context.
- New `Contextual` interface for converting value objects to log context. This is now extended by the `Identifier`
  interface.
- All middleware that log messages are now injected with the new log context factory class. This allows the conversion
  of messages and result objects to be customised by writing an implementation of this interface. This dependency
  injection is optional, as the package provides its own implementation that is used by default.

### Changed

- **BREAKING** The `ObjectContext` class has been renamed to `ObjectDecorator` and the static `from()` method has been
  removed. Use the new `ContextFactory` implementation instead.
- **BREAKING** The `ResultContext` class has been renamed to `ResultDecorator` and the static `from()` method has been
  removed. Use the new `ContextFactory` implementation instead.

## [3.0.0-rc.2] - 2025-01-18

### Added

- New test classes for driven ports and the domain event dispatcher. These are intended to make setting up unit and
  integration tests easier. They can also be used as fakes while you build your real implementation. The classes are in
  the `Testing` namespace and are:
    - `Testing\FakeDomainEventDispatcher`
    - `Testing\FakeExceptionReporter`
    - `Testing\FakeOutboundEventPublisher`
    - `Testing\FakeQueue`
    - `Testing\FakeUnitOfWork`
- Properties on message classes can now be marked as sensitive so that they are not logged. This is an alternative to
  having to implement the `ContextProvider` interface. Mark a property as sensitive using the
  `CloudCreativity\Modules\Toolkit\Loggable\Sensitive` attribute.

## [3.0.0-rc.1] - 2025-01-12

### Added

- Commands can now be queued by the presentation and delivery layer via the `CommandQueuer` port. Refer to the command
  documentation for details.

### Changed

- **BREAKING** Moved the `Message`, `Command`, `Query`, and `IntegrationEvent` interfaces to the `Toolkit\Messages`
  namespace. This is to make it clearer that these are part of the toolkit, not the application or infrastructure
  layers. It matches the `Result` and `Error` interfaces that are already in the `Toolkit\Result` namespace. I.e.
  now the toolkit contains both the input and output interfaces.

### Removed

- **BREAKING** The `CommandDispatcher` driving port no longer has a `queue()` method. Use the new `CommandQueuer` port
  instead.

## [2.0.0] - 2024-12-07

### Changed

- **BREAKING** Removed the sub-namespaces for ports provided by this package, i.e.:
    - `Contracts\Application\Ports\Driven` all interfaces are no longer in sub-namespaces; and
    - `Contracts\Application\Ports\Driven` also has the same change.
- **BREAKING** Renamed the `InboundEventBus\EventDispatcher` port to `InboundEventDispatcher`.
- **BREAKING** Renamed the `OutboundEventBus\EventPublisher` port to `OutboundEventPublisher`.
- Upgraded to PHPStan v2.

## [2.0.0-rc.3] - 2024-10-13

### Added

- The result class now has a `Result::fail()` static method to create a failed result. This is an alias of the
  existing `Result::failed()` method.
- **BREAKING** The `Entity` interface (and therefore the `Aggregate` interface too) now has a `getIdOrFail()` method on
  it. Although technically breaking, if you are using the `IsEntity` or `IsEntityWithNullableId` traits then this method
  is already implemented.
- New `AggregateRoot` interface so that an aggregate root can be distinguished from a regular aggregate or entity.

### Changed

- Remove deprecation message in PHP 8.4.

## [2.0.0-rc.2] - 2024-07-27

### Added

- The `Uuid` identifier class now has a `getBytes()` method
- Can now get a nil UUID from the `Uuid::nil()` static method.

### Changed

- Made resolution of inner handlers lazy in all buses. In several the handler was immediately resolved, so that the
  handler middleware could be calculated. Buses that support handler middleware now first pipe through the bus
  middleware, then resolve the inner handler, then pipe through the handler middleware. This allows inner handler
  constructor injected dependencies to be lazily resolved after the bus middleware has executed. This is important when
  using the setup and teardown middleware for bootstrapping services that may be injected into the inner handler. Buses
  that now lazily resolve inner handlers are:
    - Command bus
    - Query bus
    - Inbound integration event bus
    - Outbound integration event bus
    - Queue bus

## [2.0.0-rc.1] - 2024-05-07

**Refer to the [Upgrade Guide.](./docs/guide/upgrade.md)**

### Added

- **BREAKING** The command bus interface now has a `queue()` method. Our command dispatcher implementation has been
  updated to accept a queue factory closure as its third constructor argument. This is an optional argument, so this
  change only breaks your implementation if you have manually implemented the command dispatch interface.
- The `FailedResultException` now implements `ContextProvider` to get log context from the exception's
  result object. In Laravel applications, this means the exception context will automatically be logged.
- The `Result` interface has a new `abort()` method. This throws a `FailedResultException` if the result is not
  successful.
- The inbound integration event handler container now accepts an optional factory for a default handler. This can be
  used to swallow inbound events that the bounded context does not need to consume. We have also added
  a `SwallowInboundEvent` handler that can be used in this scenario.

### Changed

- **BREAKING** Package now uses a _hexagonal architecture_ approach, which helps clarify the relationship between the
  application and infrastructure layers. This means a number of interfaces have been moved to
  the `Contracts\Application\Ports` namespace, with them differentiated between driving and driven ports.
- **BREAKING** As a number of interfaces had to be moved to a `Ports` namespace, we've tidied them all up by removing
  the `Interface` suffix and moving them to a `Contracts` namespace.
- **BREAKING** We've also removed the `Trait` suffix from traits. To avoid collisions with interfaces, we've used an
  `Is` prefix where it makes sense. For example, `EntityTrait` has become `IsEntity`.
- **BREAKING** The `DomainEventDispatching` namespace has been moved from `Infrastructure` to `Application`. This was
  needed for the new hexagonal architecture approach, but also makes it a lot clearer that domain events are the way the
  domain layer communicates with the application layer.
- **BREAKING** The event bus implementation has been split into an inbound event bus (in the application layer) and an
  outbound event bus (in the infrastructure layer). With the new hexagonal architecture, this changes was required
  because inbound events are received via a driving port, while outbound events are published via a driven port.
- **BREAKING** Refactored the queue implementation so that commands are queued. The queue implementation was previously
  not documented. There is now complete documentation in
  the [Asynchronous Processing chapter](docs/guide/application/asynchronous-processing.md) Refer to that documentation
  to upgrade your implementation.
- **BREAKING** For clarity, the following classes have had their `pipeline` constructor argument renamed
  to `middleware`. You will need to update the construction of these classes if you are using named arguments:
    - `Application\Bus\CommandDispatcher`
    - `Application\Bus\QueryDispatcher`
    - `Application\InboundEventBus\EventDispatcher`
    - `Application\DomainEventDispatching\Dispatcher`
    - `Application\DomainEventDispatching\DeferredDispatcher`
    - `Application\DomainEventDispatching\UnitOfWorkAwareDispatcher`
- **BREAKING** The command and query validators have been merged into a single class - `Application\Bus\Validator`. This
  is because there was no functional difference between the two, so this tidies up the implementation.
- **BREAKING** Renamed the bus `MessageMiddleware` interface to `BusMiddleware` interface. Also changed the type-hint
  for the message from `Message` to `Command|Query`. This makes this interface clearer about its purpose, as it is
  intended only for use with commands and queries - i.e. not integration event messages.
- **BREAKING** the `ResultContext` and `ObjectContext` helper classes have been moved to the `Toolkit\Loggable`
  namespace.
- **BREAKING** The `Result::value()` method now throws a `FailedResultException` if the result is not successful.
  Previously it threw a `ContractException`.
- **BREAKING** The unit of work implementation has been moved to the `Application\UnitOfWork` namespace. Previously it
  was in `Infrastructure\Persistence`. This reflects the fact that the unit of work manager is an application concern.
  The unit of work interface is now a driven port.

### Removed

- **BREAKING** The pipeline builder factory was no longer required, so the following classes/interfaces have been
  deleted. Although breaking, this is unlikely to affect your implementation as these classes were only used internal
  within our bus and dispatch implementations.
    - `Toolkit\Pipeline\PipelineBuilderFactoryInterface`
    - `Toolkit\Pipeline\PipelineBuilderFactory`
- **BREAKING** Removed the following previously deprecated event bus middleware:
    - `LogOutboundIntegrationEvent` - use `Infrastructure\OutboundEventBus\Middleware\LogOutboundEvent` instead.
    - `LogInboundIntegrationEvent` - use `Application\InboundEventBus\Middleware\LogInboundEvent` instead.
- **BREAKING** Removed the `Infrastructure::assert()` helper. This was not documented so is unlikely to be breaking.

## [1.2.0] - 2024-04-05

### Added

- New integration event middleware:
    - `NotifyInUnitOfWork` for notifiers that need to be executed in a unit of work. Note that the documentation for
      Integration Events incorrectly showed the `ExecuteInUnitOfWork` command middleware being used.
    - `SetupBeforeEvent` for doing setup work before an integration event is published or notified, and optionally
      teardown work after.
    - `TeardownAfterEvent` for doing teardown work after an integration event is published or notified.
    - `LogInboundEvent` for logging that an integration event is being received.
    - `LogOutboundEvent` for logging that an integration event is being published.

### Deprecated

- The following integration event middleware are deprecated and will be removed in 2.0:
    - `LogInboundIntegrationEvent`: use `LogInboundEvent` instead.
    - `LogOutboundIntegrationEvent`: use `LogOutboundEvent` instead.

## [1.1.0] - 2024-03-14

### Added

- Allow an outbound integration event handler to implement a `publish()` method. The `handle()` method is still
  supported, but `publish()` makes more sense to describe what the handler does with the event it has been given.

### Fixed

- Added missing UUID 7 and 8 methods to the UUID factory interface.
- The `Result::error()` method now correctly returns the first error message even if it is not on the first error in the
  list.

## [1.0.0] - 2024-03-09

### Removed

- **BREAKING** The following deprecated interfaces have been removed:
    - `Bus\CommandInterface` use `Toolkit\Messages\CommandInterface` instead.
    - `Bus\QueryInterface` use `Toolkit\Messages\QueryInterface` instead.
    - `Bus\DispatchThroughMiddleware` use `Toolkit\Messages\DispatchThroughMiddleware` instead.
    - `Infrastructure\Log\ContextProviderInterface` use `Toolkit\Loggable\ContextProviderInterface` instead.

## [1.0.0-rc.2] - 2024-03-06

### Added

- New `FailedResultException` for throwing result objects that have not succeeded.

### Changed

- **BREAKING**: The `UnitOfWorkAwareDispatcher` now queues deferred events to be dispatched before the unit of work
  commits. Previously it queued them for after the commit. This changes allows communication between different domain
  entities to occur _within_ the unit of work, which is the correct pattern. For example, if an entity or aggregate root
  needs to be updated as a result of another entity or aggregate dispatching a domain event. It also allows an _outbox_
  pattern to be used for the publishing of integration events. This is a breaking change because it changes the order in
  which events and listeners are executed. Listeners that need to be dispatched after the commit should now implement
  the `DispatchAfterCommit` interface.

### Fixed

- The `ExecuteInUnitOfWork` middleware now correctly prevents the unit of work committing if the inner handler returns a
  failed result. Previously the unit of work would have committed, which was incorrect for a failed result.

## [1.0.0-rc.1] - 2024-02-23

### Added

- New event bus notifier implementation that was previously missing. This completes the event bus implementation.
- New message interfaces (command, query, integration event) added to the toolkit.
- New loggable context provider interface added to the toolkit.
- Module basename now supports namespaces where an application only has a single bounded context.

### Changed

- **BREAKING** Moved the following interfaces to the `Toolkit\Messages` namespace:
    - `MessageInterface`
    - `IntegrationEventInterface`
- **BREAKING** Interfaces that type-hinted `Bus\CommandInterface`, `Bus\QueryInterface` or `Bus\MessageInterface` now
  type-hint the new interfaces in the `Toolkit\Messages` namespace.
- **BREAKING** Moved the `EventBus` implementation from `Infrastructure\EventBus` to `EventBus`. In Deptrac, this
  namespace is now part of the _Application Bus_ layer. Renamed the publisher handler and publisher handler containers
  to integration event handler and container - so that they can be used for both the publisher and notifier
  implementations.
- **BREAKING** Removed the `EventBus\PublishThroughMiddleware` interface. Use the
  `Toolkit\Messages\DispatchThroughMiddleware` interface instead.

### Removed

- **BREAKING** removed the `deptrac-layers.yaml` file, in favour of applications including the classes in their own
  Deptrac configuration.

### Deprecated

- The `Bus\CommandInterface`, `Bus\QueryInterface` and `Bus\DispatchThroughMiddleware` interfaces have been deprecated
  in favour of the new interfaces in the `Toolkit\Messages` namespace.
- The `Infrastructure\Log\ContextProviderInterface` is deprecated in favour of the new
  `Toolkit\Loggable\ContextProviderInterface` interface.

## [0.6.1] - 2024-02-09

### Fixed

- Removed `final` from the `DeferredDispatcher` and `UnitOfWorkAwareDispatcher` classes so that they can be extended.

## [0.6.0] - 2024-02-07

### Added

- New `DeferredDispatcher` class for dispatching domain events when not using a unit of work.
- New UUID factory interface and class, that wraps the `ramsey/uuid` factory to return UUID identifiers.
- GUIDs that wrap UUIDs can now be created via the static `Guid::fromUuid()` method.
- New `SetupBeforeDispatch` and `TearDownAfterDispatch` bus middleware, that can be used either to set up (and
  optionally
  tear down) application state around the dispatching of a message, or to just do tear down work.
- The `EventBus` namespace now has a working implementation for publishing integration events.
- Can now provide a closure to the `ListOfErrorsInterface::first()` method to find the first matching error.
- Added the following methods to the `ListOfErrorsInterface`:
    - `contains()` - determines whether the list contains a matching error.
    - `codes()` - returns an array containing the unique error codes in the list.
- Added an `ErrorInterface::is()` method to determine whether an error matches a given code.

### Changed

- **BREAKING** - renamed the domain event `Dispatcher` class to `UnitOfWorkAwareDispatcher`.
- **BREAKING** - removed the `IntegrationEvents` namespace and moved to the `Infrastructure\EventBus` namespace.
- **BREAKING** - the `IntegrationEventInterface` now expects the UUID to be an identifier UUID, not a Ramsey UUID.
- The UUID factory from the `ramsey/uuid` package is now used when creating new UUID identifiers.

### Fixed

- The unit of work manager now correctly handles re-attempts so that deferred events are not dispatched multiple times.

## [0.5.0] - 2023-12-02

### Added

- New `LazyListOfIdentifiers` class for lazy iteration over a list of identifiers.
- Log context for a result now includes the value if it is a scalar value (string, integer, float, or boolean).

### Changed

- BREAKING: add the `$stack` property to the `ListTrait` and `KeyedSetTrait` traits, and use generics to indicate the
  value they hold. This is breaking because it will cause PHPStan to fail for existing classes the use these traits.
- BREAKING: renamed the `LazyIteratorTrait` to `LazyListTrait` and defined its values using generics.

## [0.4.0] - 2023-11-30

### Added

- Log context for a result now includes the value if it implements `ContextProviderInterface` or `IdentifierInterface`.
- BREAKING: added a `safe` method to the `ResultInterface`, that gives access to the result value without throwing an
  exception if the result is an error.

### Fixed

- Remove `EntityTrait::getId()` nullable return type as it is always set.
- Fix generic return type on `Result::ok()` method.

## [0.3.0] - 2023-11-29

### Changed

- BREAKING: moved the `Bus\Results` namespace to `Toolkit\Result`. As part of this move, the interfaces and classes in
  this namespace no longer implement the log `ContextProviderInterface`, as this is an infrastructure dependency.
  Instead, the new `Infrastructure\Log\ObjectContext` and `Infrastructure\Log\ResultContext` class can be used to create
  context for either a result or an object.
- All constructor arguments for the `Toolkit\Result\Error` object are now optional. This allows named arguments to be
  used when creating an error object.
- The `Toolkit\Result\Error` object can now accept only a code, previously it had to have a message.
- The following interfaces no longer extend the log `ContextProviderInterface`. Instead, classes only need to implement
  that log interface if they need to customise how that class is logged.
    - `Bus\MessageInterface`
    - `Infrastructure\Queue\QueueableInterface`

## [0.2.0] - 2023-11-22

### Added

- The command and query validators now allow rules to return `null` to indicate no errors.
- The following dispatchers now accept pipeline builder factories or pipeline containers into their constructor. This
  simplifies creating them, as in most cases a pipeline container can be provided from a dependency helper.
    - `CommandDispatcher`
    - `QueryDispatcher`
    - `DomainEventDispatching\Dispatcher`
    - `Queue`

### Changed

- BREAKING: changed the `ErrorIterableInterface` to `ListOfErrorsInterface`. Result objects now only accept list of
  errors. The `KeyedSetOfErrors` class can be used to convert a list into a keyed set if needed. This helps simplify
  the error handling logic, which was overly complex by having a generic error iterable interface that could either be
  a list or a keyed set.
- BREAKING: The error interface no longer extends `Stringable`. Use `$error->message()` instead, or compose a string
  from multiple properties of the error object.
- BREAKING: The code on an error object is now type-hinted as a `BackedEnum` or `null` - previously it was `mixed`.
  Error codes should be from a defined list, therefore an enum is the correctly defined type.
- BREAKING: The `PipelineBuilderFactory::cast()` method has been renamed `make()`.

### Removed

- BREAKING: removed the `IterableInterface` as there is no need for a list and a keyed set to inherit from the same
  interface.

## [0.1.0] - 2023-11-18

Initial release.

[7.0.2]: https://github.com/cloudcreativity/php-ddd-modules/compare/v7.0.1...v7.0.2

[7.0.1]: https://github.com/cloudcreativity/php-ddd-modules/compare/v7.0.0...v7.0.1

[7.0.0]: https://github.com/cloudcreativity/php-ddd-modules/compare/v6.1.2...v7.0.0

[6.1.2]: https://github.com/cloudcreativity/php-ddd-modules/compare/v6.1.1...v6.1.2

[6.1.1]: https://github.com/cloudcreativity/php-ddd-modules/compare/v6.1.0...v6.1.1

[6.1.0]: https://github.com/cloudcreativity/php-ddd-modules/compare/v6.0.1...v6.1.0

[6.0.1]: https://github.com/cloudcreativity/php-ddd-modules/compare/v6.0.0...v6.0.1

[6.0.0]: https://github.com/cloudcreativity/php-ddd-modules/compare/v5.2.0...v6.0.0

[5.2.0]: https://github.com/cloudcreativity/php-ddd-modules/compare/v5.1.0...v5.2.0

[5.1.0]: https://github.com/cloudcreativity/php-ddd-modules/compare/v5.0.0...v5.1.0

[5.0.0]: https://github.com/cloudcreativity/php-ddd-modules/compare/v5.0.0-rc.4...v5.0.0

[5.0.0-rc.4]: https://github.com/cloudcreativity/php-ddd-modules/compare/v5.0.0-rc.3...v5.0.0-rc.4

[5.0.0-rc.3]: https://github.com/cloudcreativity/php-ddd-modules/compare/v5.0.0-rc.2...v5.0.0-rc.3

[5.0.0-rc.2]: https://github.com/cloudcreativity/php-ddd-modules/compare/v5.0.0-rc.1...v5.0.0-rc.2

[5.0.0-rc.1]: https://github.com/cloudcreativity/php-ddd-modules/compare/v4.1.0...v5.0.0-rc.1

[4.1.0]: https://github.com/cloudcreativity/php-ddd-modules/compare/v4.0.0...v4.1.0

[4.0.0]: https://github.com/cloudcreativity/php-ddd-modules/compare/v3.4.0...v4.0.0

[3.4.0]: https://github.com/cloudcreativity/php-ddd-modules/compare/v3.3.1...v3.4.0

[3.3.1]: https://github.com/cloudcreativity/php-ddd-modules/compare/v3.3.0...v3.3.1

[3.3.0]: https://github.com/cloudcreativity/php-ddd-modules/compare/v3.2.0...v3.3.0

[3.2.0]: https://github.com/cloudcreativity/php-ddd-modules/compare/v3.1.0...v3.2.0

[3.1.0]: https://github.com/cloudcreativity/php-ddd-modules/compare/v3.0.0...v3.1.0

[3.0.0]: https://github.com/cloudcreativity/php-ddd-modules/compare/v3.0.0-rc.2...v3.0.0

[3.0.0-rc.2]: https://github.com/cloudcreativity/php-ddd-modules/compare/v3.0.0-rc.1...v3.0.0-rc.2

[3.0.0-rc.1]: https://github.com/cloudcreativity/php-ddd-modules/compare/v2.0.0...v3.0.0-rc.1

[2.0.0]: https://github.com/cloudcreativity/php-ddd-modules/compare/v2.0.0-rc.3...v2.0.0
