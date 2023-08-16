# Introduction

As part of Phase 1 of the application framwork review, this page will serve as a scratch-pad for producing some of the documentation needed by the review. This includes scope (functional areas and packages which implement those functions) and review targets (linting, design principles, etc), as well as the priority of items within those identified areas.

# Functional Areas

Here, "application framework" refers to common code and utilities that are shared between multiple groups within DUNE-DAQ.

## Infrastructure

* DAQ Applications
* DAQ Modules
* Connections between DAQ Modules
* Instantiation and Initialization

## Utilities

* Name resolution
* Operational Monitoring Interface
* Command Interface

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

## Entirely Out-Of-Scope

* nd*, fd*

# Review Targets

## Technical Debt

* Code Style
* Linting (e.g. clang-tidy)
* Language Features (Use C++20)
* Documentation
  * Comments
  * User Guides
  * API Documentation

## Quality Assurance

* Unit Test Coverage
* Integration tests

## Software Design

* Code organization
* Use of of consistent design patterns
* Code maintainability across packages
* Clarity of purpose
* Encapsulation