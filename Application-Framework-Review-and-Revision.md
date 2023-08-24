# Introduction

As part of Phase 1 of the application framwork review, this page will serve as a scratch-pad for producing some of the documentation needed by the review. This includes scope (functional areas and packages which implement those functions) and review targets (linting, design principles, etc), as well as the priority of items within those identified areas.

# Functional Areas

Here, "application framework" refers to common code and utilities that are shared between multiple groups within DUNE-DAQ.

## Infrastructure

* DAQ Applications
* DAQ Modules
* Services
   1. Role, definition, interaction with modules, implementation guidelines
   2. New services (e.g. REST interface for on-demand monitoring info)
* Connections between DAQ Modules
   1. IOManager interfaces
   2. Encapsulation within module
* Instantiation and Initialization

## Utilities

* Name resolution
* Operational Monitoring Interface. Three items need to change in the near future and will require review. 
   1. `get_info` might change to reflect the use of a new protobuf schema for operational monitoring
   2. We need to develop a new interface that is able to push_info. This has to be done in a way that creates consistent source_id structure with respect to the standard `get_info`. 
   3. ERS objects are not aware of the DAQModule that generated them. Is it possible to find a way for anything in the appfwk to obtain the name of the DAQModule that created it? 

* Command Interface
* Serialization
    1. Review use of serializable declaration (`DUNE_DAQ_SERIALIZABLE`) potentially addressing ambiguity/non-uniqueness/failure modes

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
* APIs
* Interactions

## Software Design

* Code organization
* Use of consistent design patterns
* Code maintainability across packages
* Clarity of purpose
* Encapsulation

## Quality Assurance

* Unit Test Coverage
* Integration tests

## Technical Debt

* Code Style
* Linting (e.g. clang-tidy)
* Language Features (Use C++20)
* Documentation
  * Comments
  * User Guides
  * API Documentation



