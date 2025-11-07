# Patina Breaking Changes & Refactoring

## Executive Summary

Breaking changes and refactoring is critical for the success of Patina.  Due to numerous fundamental design choices Patina encourages refactoring and breaking changes when needed.
* __Monolithic compile__: means the rust compiler will identify the impact of a change and what code needs to be updated.
* __Rust language features (private/public, strong type checker, lifetimes, unsafe and safe comments)__: these features engage the compiler and static analysis system to insure execution compatibility. 
* __Leverage crate ecosystem__: This means more code is outside of our projects control and will make changes in response to their project.  The project will fix CVEs and maintain their own project.    
* __Semantic versioning__: By following well defined versioning rules integration work and effort is more predictable.  
* __Unit testing__: With high test coverage and appropriate function design changes can be validated using unit tests and regressions can be prevented.


Compile time breaking changes should be viewed as the best solution.  With these fundamentals in place, fear of change/lack of confidence should be a concern of the past.  

## Overview

Breaking changes and a projects ability to refactor code is critical for the overall longevitity, sustainability, and health of a code base.  In the system firmware space, a space with long supply chains, complex depenencies, and an extreme focus on compatibility/reliability; refactoring code and updating platforms has always been hard.  So hard that it is almost non-existant in practice.  Most system firmware is out of date before even shipping and devices gettings updates is an anomoloy.  Those updates are usually very targeted in their changes to address known vulnerabilities or broken customer critical functionality.

Another aspect of the system firmware industry is that most of the supply chain shares source code.  Often there is Edk2 (or something Edk2 like) plus Silicon Vendor reference code, plus some firmware features (IFV or custom), and then finally the platform modifications for the board layout and custom aspects of the product.  Each step in the supply chain makes modification to the source code, overrides certain functionality, and then passes it a long the supply chain often with proprietary licenses and NDAs so public review isn't possible.  

We also see a common practice in the industry where each product is a "fork" of a code base.  Because most UEFI code is shared and supported as source code




As part of moderizing firmware projects, aligning with the larger embedded ecosystem, and leveraging native package management (external crates) 

This style allows the compiler to catch issues and inform the integrator of the necessary work.  Required documentation associated with semantic versioning will provide consistant information about the resolution.  Finally a focus on unit tests and high coverage allows for lower risk of regressions. 

* __Compile time resolution of implementation__:  Service
