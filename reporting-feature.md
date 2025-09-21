# Automated Reporting Feature
## Product requirement
A customer requires an automated reporting feature. The reports require a long running process to
aggregate the data from a database and a file store and do complex image processing. The resulting
report data will be compiled into a pdf summary and emailed to the subscribed users at a regular
interval. We have a very large user base and expect this new feature to be used heavily.
### User stories:
- As a user I expect to subscribe to a weekly report
- As a user I expect the report to be sent via email
## Current system:
We have a product that allows users to store documents containing data related to the patients
participating in a clinical trial. This data takes the form of tabular database data (a nosql collection
called “Documents”), text files and images (stored in s3). This product is composed of an API for
handling file upload and viewing and crud for the metadata associated to the files. There is also a
front end browser client to consume this API.
### Technical Details:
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
User is already logged in when accessing WeeklyReporter page.
### Permissions
The current state does not describe existing permission management system, nor if it exists. For the purposes of this
document we will make assumption that one such system exists and that new feature does not require significant changes
to it in order to operate properly.
### Tenancy
In relation to previous, it is not stated whether existing application is single or multi tenant. We will assume that
it is multi tenant and that file access authorizations is already handled within existing permission system.
### File collection
We do not know how the files for reporting are selected, whether all of them are processed or only a subset based on
some criteria. We will assume that all files created up to a point of report generation start are processed for each report.
### General
All previous assumptions aim to abstract out authorization related logic to a separate component(s) so that those
required for this feature can focus on report generation itlself. All the necessary authorization logic can be
considered as already existing or it can be added independently of this feature.
## Out of scope
This solution will not try to solve the case of files that are created and deleted in the interval between two report
generations, i.e. such files will not have an impact on generated reports.
## Solution design
### Logical layer
This section aims to identify logical modules or components that will be responsible for implementing various aspects
of the new feature. It is important to note that components identified here are just logical elements of the design and
do not imply technical implementation (e.g. them being separated in the diagram does not require independent deployment).

![Logical components](img/logical-components.png "Logical components")
#### Diagram walkthrough
1. We will expose a page on the UI that will allow a user to register for receiving weekly reports. Here we can,
optionally, offer posibility for a user to specify email address to which we will send reports.
2. The backend for this UI will validate request with an AuthN/Z module where we can, if and when it is needed, introduce
validation of the given email against some rule, validate rules of who can register for reports, and similar.
The purpose of this step is to give us flexibility in managing permissions related to different setups
(single vs multi tenant) and different customer requirements, without affecting the core feature behavior.
3. If request for registration is valid, we will update the user registry so that the rest of the system is aware which
users should receive reports.
4. There will be a scheduling mechanism that will initiate report generation on a given interval.
5. The order of this step depends on single vs multi tenant setup. In assumed multi tenant approach, we need to fetch
users before generating report in order to make appropriate file selections based on users' organization. The selection
process would be part of Documents<sup>[1](#endnotes)</sup> component, not ReportComposer. If we have single tenant setup then we can perform this
step right before invoking emailer (step 9) just to fetch emails.
6. ReportComposer will fetch both metadata and file contents from Documents in batches. Therefore, Documents will need
to provide new endpoint for paginated listing of all files updated before given timestamp. If there are any additional
criteria for file selection, except permissions, this endpoint should support it as well. Leaning on logic described in
step 2, if there is a need for checking users' permissions to access files, Documents should comunicate with AuthN/Z to
do that.
7. ReportComposer should asynchronously send data for processing to all three processors. Both content and image
processor should receive all the files and be capable of processing only those for which they are responsible. This
reasoning will be explained in more detail in dedicated [section](#content-and-image-processing).
8. ReportComposer will gather and persist all processor responses and once complete it will send this data to PdfCreator
for generating PDF.
9.  With generated PDF, ReportComposer will call Emailer passing along the list of emails. Emailer is responsible for
making sure we do not appear as spammers on the network.
#### Content and image processing
The current system does not hold information of file type, therefore we have two options:
1. extending Documents to hold this info and:
   1. letting user specify the type when creating file [(`POST /api/documents`)](#api) or
   2. automatically determining the type during creation
      1. based on file extension or
      2. based on file content (similar to expected approach for proposed solution).
2. Determining type during report generation/file processing (as proposed in this solution).

We opted for the second approach because:
- user might provide wrong type,
- automatically determining based on file extension can also misidentify files,
- automatically determining based on file content adds latency and failure point to critical path. Also, it affects all the files even if not all of them will be used for reporting.

Since report generation is not time critical, compared to file creation, and handling corrupted or unsupported files
should be part of ReportComposer logic, it is more suitable to determine file type during its processing.
## Endnotes
[1]: Documents component refers to Documents collection and associated API together.