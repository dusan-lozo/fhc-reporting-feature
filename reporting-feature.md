# Automated Reporting Feature

## Product requirements
A customer requires an automated reporting feature. The reports require a long running process to
aggregate the data from a database and a file store and do complex image processing. The resulting
report data will be compiled into a pdf summary and emailed to the subscribed users at a regular
interval. We have a very large user base and expect this new feature to be used heavily.

### User stories
- As a user I expect to subscribe to a weekly report
- As a user I expect the report to be sent via email

## Current system
We have a product that allows users to store documents containing data related to the patients
participating in a clinical trial. This data takes the form of tabular database data (a nosql collection
called “Documents”), text files and images (stored in s3). This product is composed of an API for
handling file upload and viewing and crud for the metadata associated to the files. There is also a
front end browser client to consume this API.

### Technical details

#### Documents collection
```
{
    _id: ObjectId, // Unique identifier of the document db record
    Filename: String, // Human readable file name
    FileLocation: String, // Points to s3 Bucket and path
    Size: Number, // The size of the file in bytes
    MD5: String // The md5 hash of the file
}
```
#### API
```
POST /api/documents
- Creates a document with a file name and the binary data
GET /api/documents/{id}
- Gets the document db record
PATCH /api/documents/{id}
- Updates the document db record (any property except _id)
DELETE /api/documents/{id}
- Deletes the document db record and s3 file
GET /api/documents/{id}/file- Download the document file
```

## Assumptions
The user is already logged in when accessing the WeeklyReporter page.

### Permissions
The current state does not describe an existing permission‑management system, nor whether one exists. For the purposes
of this document, we will assume that such system exists and that the new feature does not require significant changes
 to it in order to operate properly.

### Tenancy
Related to the previous point, it is not stated whether the existing application is single‑ or multi‑tenant. We will
assume that it is multi‑tenant and that file‑access authorization is already handled within the existing permission
system.

### File collection
We do not know how the files for reporting are selected—whether all of them are processed or only a subset based on
some criteria. We will assume that all files created up to the start time of report generation are processed for each
report.

### General
All previous assumptions aim to abstract authorization‑related logic to separate component(s) so that those required
for this feature can focus on report generation itself. All necessary authorization logic can be considered already
existing, or it can be added independently of this feature.

## Out of scope
This solution will not attempt to solve the case of files that are created and deleted in the interval between two
report generations; such files will not impact generated reports. If we were to handle this case, we would probably add
soft delete and some scheduling mechanism for deleting soft-deleted files after some period of time.

## Solution design

### Logical layer
This section identifies logical modules or components that will be responsible for implementing various aspects of the
new feature. It is important to note that components identified here are just logical elements of the design and do not
 imply a technical implementation (e.g., being separated in the diagram does not require independent deployment).

![Logical components](img/logical-components.png "Logical components")

#### Diagram walkthrough
1. We will expose a page in the UI that allows a user to subscribe for weekly reports. Here we can, optionally,
offer the possibility for a user to specify an email address to which we will send the reports.
2. The backend for this UI will validate the request with an AuthN/Z module where we can, if and when needed, validate
 the given email against certain rules, validate who can register for reports, and perform similar checks. The purpose
of this step is to give us flexibility in managing permissions related to different setups (single‑ vs multi‑tenant)
and different customer requirements, without affecting the core feature behavior.
3. If the registration request is valid, we will update the user registry so that the rest of the system is aware which
 users should receive reports.
4. There will be a scheduling mechanism that will initiate report generation at a given interval.
5. The order of this step depends on the single‑ vs multi‑tenant setup. In the assumed multi‑tenant approach, we need
to fetch users before generating the report in order to make appropriate file selections based on the users’
organizations. The selection process would be part of the Documents<sup>[1](#endnotes)</sup> component, not
ReportComposer. If we have a single‑tenant setup, then we can perform this step right before invoking the Emailer
(step 9) just to fetch emails.
1. ReportComposer will fetch both metadata and file contents from Documents in batches. Therefore, Documents will need
 to provide a new endpoint for paginated listing of all files created before a given timestamp. If there are any
additional criteria for file selection, besides permissions, this endpoint should support them as well. Building on the
 logic described in step 2, if there is a need to check users’ permissions to access files, Documents should
communicate with AuthN/Z to do that.
1. ReportComposer should asynchronously send data for processing to all three processors. Both the content and image
processors should receive all files and be capable of processing only those for which they are responsible. This
reasoning will be explained in more detail in a dedicated [section](#content-and-image-processing).
2. ReportComposer will gather and persist all processor responses and, once complete, will send this data to PdfCreator
 to generate the PDF.
3.  With the generated PDF, ReportComposer will call Emailer, passing along the list of emails. Emailer is responsible
for making sure we do not appear as spammers on the network.

#### Key components

##### WeeklyReporter
This component will provide logic and a GUI for managing report subscriptions. The diagram describes only registration
 process but this component should enable users to unsubscribe or, if required, change email address.

##### UserRegistry
This component encompasses report-related user data but we expect that user data component already exists and we can
 extend it for the purpose of this feature.

##### ReportComposer
This component is responsible for orchestrating report generation process. It should encompass all business logic for
composing the report. Since it is possible that processing some files and images will fail, this component should have
logic for dealing with that, for example it should resubmit those that failed with some retryable error and it should
keep track of how many failed permanently, potentially failing whole report generation if some configured threshold is
exceeded.

##### Processors
Each of the processors should act as a function, meaning it should not have side effects. It will receive a raw input
 and return corresponding data. With such setup we will have ability to scale each process as necessary.

#### Content and image processing
The current system does not hold information about file type; therefore, we have two options:
1. Extending Documents to hold this info and:
   1. let users specify the type when creating a file ([`POST /api/documents`](#api)), or
   2. automatically determine the type during creation,
      1. based on the file extension, or
      2. based on the file content (similar to the expected approach for the proposed solution).
2. Determining type during report generation/file processing (as proposed in this solution).

We opted for the second approach because:
- the user might provide the wrong type,
- automatically determining based on file extension can also misidentify files, and
- automatically determining based on file content adds latency and a failure point to the critical path. It also
affects all files, even if not all of them will be used for reporting.

Since report generation is not time‑critical compared to file creation, and handling corrupted or unsupported files
should be part of ReportComposer’s logic, it is more suitable to determine the file type during its processing.

### Technical analysis

#### Performance considerations
There are two points where we should be concerned with performance. The first being generation process itself and the
second being impact of generation on Documents performance for other activities.

##### Report generation performance
It is reasonable to expect that generating weekly report should take up to 24 hours. Above that it would affect report
delivery timeline. Anything below that would not have visible impact on users. There are two places that have the most
impact on report generation timing, fetching data from Documents and processors work. To address the first potential
issue, we will fetch data using pagination, where page size will be configurable value so we can tweak it based on real
 world metrics. Previous experience suggests that we can perform modest processing of over a billion documents within
24 hours timeframe.

Since we do not know exact nature of processing but we do know it is complex, and therefore takes time, the only option
for reaching desired performance is through horizontal scaling. To enable seamless scaling we have to keep processors
free of any side effects, including persistence. Otherwise, we would introduce complexity that can only be justified on
a huge scale.

##### Indirect impact on Documents performance
When report generation is in progress the number of queries and time it takes for them to execute in MongoDB could have
an impact on other operations over database happening at the time, increasing their latency and reducing throughput.
To address this we can introduce, or extend if already present, a replica set, where one of the replicas would be
dedicated to report reads. That way other read or write operations would be unaffected.

Additionally, we could add configurable timing on ReportComposer that would, along with pagination, allow us to control
the pace of requests from ReportComposer to Documents. It also makes sense, but is out of scope of this feature, to
have rate limiting on Documents.

#### Changes to existing system

##### New timestamps
Documents API POST and PATCH methods need to be modified to add `created` (POST) and `updated` timestamps (POST, PATCH)
to each document. We do not need to modify existing documents, especially because it could be decent amount of work,
it is enough for query for fetching documents to have additional `or created == null` criteria. There should be a new
index over at least `created` field in the database.
Strictly speaking, for this feature we only need `created` field but if we are making this change it seems reasonable
 to add both fields.

##### New endpoint
Documents API should expose new endpoint `GET /api/documents?offset=&limit=&updated= -H Authorization:...` which will
enable ReportComposer to fetch files for generating report. It should return a list of documents that satisfy criteria.

##### User registry
It is expected that we already have a component for managing users. In order to implement UserRegistry logical
component, it should be enough to just add a flag like `receivesWeeklyReport` or similar in user model and update
relevant CRUD operations to account for it. We also need a way of obtaining users that should receive the report,
e.g. a new endpoint, if we have user management as a separate service. The endpoint would return a list of:
```json
{
    "userId": "...", // id or an active session that would be used for authorization against Documents, if necessary
    "email": "report@user.org"
}
```
In future releases, this component can be extended to support users specifying email address when subscribing for
weekly report. Initially we will use the one already associated with a user.

#### Infrastructure
As mentioned in [section about logical components](#logical-layer) we do not imply exact implementation details for the
new sub-system. It heavily depends on existing state of the system and its infrastructure. We propose phased approach
where reporting initially should be implemented as the current system is. It means that if the current system is a
monolith we should add reporting as a set of modules (classes, functions) within this system. This is because otherwise
we need add to infrastructure elements, like observability, which would probably double the amount of work.
In this initial phase we would perform scaling of processors (as identified in [performance considerations](#report-generation-performance)
we only need to scale processors) through multithreading. This way we will have a base system against which we can
perform load or stress testing, obtain data, and make further technical decisions. If we measure that multithreading is
not sufficient for required scale, we can move processors into separate processes, e.g. this seems like good case for
using AWS Lambda or similar service.

Depending on the type of deployment we choose for processors, we will select appropriate queueing mechanism; for
in-process it should be some type of in-memory, thread-safe data structure and for external services we can use
RabbitMQ or AWS SQS.

ReportComposer will need its own database (or a table within some existing) to persist its state, to allow for recovery
after restart.

##### Monitoring and observability
We need to have logging and performance metrics throughout the new sub-system. In terms of logging, it is important to
capture info of user subscription and any change of its status, warn about failed content and image processing, and error
about failed email sending. Info about subscription should be part of audit logs as well.
We will rely on existing<sup>[2](#endnotes)</sup> metrics for memory, CPU, latency, and throughput, and add custom ones
to monitor data fetching and processing performance.

#### Security and compliance
As mentioned throughout this document, we rely on existing system for authentication and authorization, especially in
terms of file content access. Since this data has both PII and PHI we must make sure that we use appropriate identities
when accessing files, expecting that existing system will perform relevant audit logging.

This document proposes that processors use raw data as input. This, on one side, should reduce their complexity by
eliminating the need for managing API access but also because it will remove the need to pass authN/Z data in case we
deploy processors as AWS Lambdas.

As an additional measure of control, we could send report emails containing only link to the report and either require
users to log in to access it or make the link signed and with limited validity.

## Endnotes
[1]: Documents component refers to the Documents collection and associated API as a whole.<br/>
[2]: Something like Prometheus, assuming existing system already uses it.