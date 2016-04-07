This page describes the design of the Business Transaction Management project.

The architecture is comprised of the following high level areas, which will be discussed in more detail in other pages:

1. **Configuration service** This service provides information required to instrument various technologies being used to execute an application, and also additional business transaction specific knowledge used to label transaction instances and extract business transaction specific content/properties.

1. **Business transaction fragment capture and reporting** Instrumentation rules are used to identify relevant activities to build up a trace of a business transaction (fragment), with any additional business transaction specific data extracted from the executing application, and then report this information to the business transaction management server.

1. **Business transaction fragment collection and processing** A service is provided (currently via a REST API) to enable business transaction fragments, captured from environments executing business applications, to be reported. Once reported to the service, a stream based processing of the information is triggered to derive various information. As part of the processing stream, the original business transaction fragments, as well as information derived from these fragments, is stored in a database.

1. **Analysis of the original and derived data** An analytics service is provided that can be used to present the original and derived data in a form that can be presented to users via a UI.
