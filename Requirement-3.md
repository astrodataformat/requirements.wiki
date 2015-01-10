## Support I/O adapters

### Related Use case(s) 

[Use Case 3](https://github.com/astrodataformat/usecases/wiki/Use-Case-3)

### Description 

The format shall be capable of utilizing I/O adaptors so that one or more instances
of the format may either flow into or out of various other software/representations.

### Sub-requirements

### Requirement 3.1

The format shall support I/O adapters for REST services. Each REST I/O adapter is specially built 
for individual REST service interfaces. 

### Requirement 3.2

The format shall support I/O adapters for databases. Each database adapter is specially built for
the database type (SQL, noSQL, etc) and schema. 

#### Requirement 3.2.1

A database format I/O adapter shall be capable of creating appropriate schema to store format instances.

### Requirement 3.3

The format shall support I/O adapters which split instance information between 2 or more file instances.


