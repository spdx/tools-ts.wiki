SPDX 3 is currently not supported by the tools-ts library.
However, the library is implemented in a way that it could be easily extended to support SPDX 3.

## Entry point
The method `createDocument` serves as an entry point for the user. It takes the optional argument `spdxVersion`. Currently, this assumes the major SPDX version 2 as default and fails if any other major method is provided. This could easily be extended to also accept version 3 and create a respective document in that case.

## Implementation
SPDX 3 could be implemented in the same way SPDX 2 is currently implemented. That would include the following steps:
- a separate class `SPDX3Document` in `api` with methods that are exposed to the user
- a directory `spdx3model` where the SPDX 3 specifications are implemented in classes
- json converters that are implemented in the form of classes in `converters` that reflect the SPDX 3 json schema and provide converter functions