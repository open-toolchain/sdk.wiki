# Overview

There are currently 2 types of validation that are supported for templates:

* Schema-based validation
* Custom asyc broker-based validation

# Schema-based validation

# Custom asyc validation

There are lots of cases where the template needs to interact with the broker to validate parameters or provide a set of values to display in the UI.

For these cases we provide a mechanism to talk to the broker that provides the integration - it is called APV (stands for "authorize, populate and validate").

APV describes the steps of the validation protocol - first a check for authorization occurs, then the broker is given a change to populate the form with some values and finally the broker is given the opportunity to validate the contents of a form.

There are 2 parts to enabling custom validation for a service:

i) adding the validator to the broker catalog service definition
ii) implementing the apv protocol in the broker code to handle your service's needs


### Adding validator to broker catalog

### Implementing the apv protocol

As mentioned previously, the APV protocol consists of 3 different parts: authorize, populate and validate. Users are free to implement as much of the protocol as is useful for their particular needs. 


 

