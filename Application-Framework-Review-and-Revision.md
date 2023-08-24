# Introduction

As part of Phase 1 of the application framwork review, this page will serve as a scratch-pad for producing some of the documentation needed by the review. This includes scope (functional areas and packages which implement those functions) and review targets (linting, design principles, etc), as well as the priority of items within those identified areas.

# Functional Areas

Here, "application framework" refers to common code and utilities that are shared between multiple groups within DUNE-DAQ.

## Infrastructure

* DAQ Applications
  * The main() method, command-line parameters
* DAQ Modules
* Services
   1. Role, definition, interaction with modules, implementation guidelines
   2. Identify new services that may be needed (e.g. REST interface for on-demand monitoring info)
* Connections between DAQ Modules
   1. IOManager interfaces
   2. Encapsulation within module
* Instantiation and Initialization

## Interfaces

* Operational Monitoring Interface. Three items need to change in the near future and will require review. 
   1. `get_info` might change to reflect the use of a new protobuf schema for operational monitoring
   2. We need to develop a new interface that is able to push_info. This has to be done in a way that creates consistent source_id structure with respect to the standard `get_info`. 
   3. Get the name of component that creates a message or metric
* Command Interface
  * Command to Application, passed to DAQ Modules
* Logging Interface
  * ERS Exception Objects, TLOG, ers:: logging methods
  * ERS objects are not aware of the DAQModule that generated them. Is it possible to find a way for anything in the appfwk to obtain the name of the DAQModule that created it? 

## Utilities

* Name resolution
* Serialization
    1. Review use of serializable declaration (`DUNE_DAQ_SERIALIZABLE`) potentially addressing ambiguity/non-uniqueness/failure modes
* Timestamp Estimation
* (Maybe) Integration Test Suite
  * Uses nanorc and daqconf which are external tools

## Common Implementations

* IPM/IOManager
* DefaultDataHandler

# Packages

## Entirely In-Scope

* appfwk
* ipm
* iomanager
* utilities

## Partially In-Scope (Along with specific in-scope classes/subdirectories)
* opmonlib
* ers
* erskafka
* kafkaopmon

## Entirely Out-Of-Scope

* nd*, fd*

# Review Targets

## Framework Architecture
* Class structure
  * Composition, how things work together
* APIs
* Interactions

## Software Design

* Code organization
  * Combine packages where separation may not make sense (e.g. serialization, ipm, iomanager)
* Use of consistent design patterns
* Code maintainability across packages
* Clarity of purpose
* Encapsulation

## Quality Assurance

* Unit Test Coverage
* Targeted test applications
* Integration tests
  * minimal_system_quick_test and listrev
  * Make sure that they cover framework use-cases

## Technical Debt

* Code Style
  * Does updating C++ standard affect the style guide (e.g. changes to auto)
* Linting (e.g. clang-tidy)
  * Review of NOLINT usage
* Language Features (Use C++20)
  * jthread instead of wrappers
  * Concepts? -> Patterns in readout code
  * Ranges and views -> Fragment
* Documentation
  * Comments
  * User Guides
  * API Documentation



