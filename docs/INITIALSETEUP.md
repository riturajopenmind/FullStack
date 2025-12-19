## Prerequisites
1. NodeJs
2. SQLite
3.Terminal
4. A text Editor


## Installation
    npm add -g @sap/cds-dk


* Some Commands below *
cds init - i
    add - a
    compile -c
    serve -s
    watch -w
    repl -r
    env -e
    build -b
    deploy -d
    version -v
    help -?

## Project Creation throgh command

cds init bookshop


npm i @sap/cds

## Assocation and compositions

## Association in SAP CAP (Loosely Coupled)

Definition (interview-ready):
Association represents a relationship between two entities where both can exist independently.

Key truth you must say clearly:

Deleting the parent does not delete the associated child.

## Composition in SAP CAP (Tightly Coupled)

Definition (interview-ready):
Composition represents a strong ownership relationship where the child cannot exist without the parent.

Key truth you must say clearly:

Deleting the parent automatically deletes the child.
Composition is used for tightly coupled entities with shared lifecycle.


## I associate two entities and I want: if there is any reference in another table, user cannot delete that record.

Ans - Use @cds.persistence.onDelete: 'RESTRICT'

entity Customers {
  key ID   : Integer;
  name     : String;
}

entity Orders {
  key ID        : Integer;
  customer      : Association to Customers
                    @cds.persistence.onDelete: 'RESTRICT';
}

## ASPECTS

An aspect in CAP is a reusable set of fields and behavior that can be applied to multiple entities without repeating code.

There are following prdefined aspects.
import { managed, cuid, uuid, temporal } from '@sap/cds/common';

1. cuid
2. managed
3. temporal
5. Currency 

Define an Aspect

aspect AuditFields {
  createdAt  : Timestamp;
  createdBy  : String;
  modifiedAt : Timestamp;
  modifiedBy : String;
}

Reuse It
entity Orders : AuditFields {
  key ID : Integer;
  total  : Decimal(9,2);
}

entity Customers : AuditFields {
  key ID : Integer;
  name   : String;
}

The managed aspect automatically maintains audit fields during CRUD operations
Built-in Aspect Example (managed)

createdAt  : Timestamp;
createdBy  : String;
modifiedAt : Timestamp;
modifiedBy : String;


## Create http request by command
cds add http
## create csv file with command
cds add data

## Querying via OData
What is $search in OData (CAP context)?

Straight definition (interview-safe):
$search is an OData system query option used to perform full-text search across searchable fields of an entity.

Your example:

/Authors?$search=Bro

By default in CAP:
$search works on String fields only
CAP decides what is searchable based on annotations / DB capability



SQLite DB in CAP is a file-based database stored on disk.
cds deploy --to sqlite:db

cds deploy

## IN-MEMORY vs SQLite
In-Memory Database (CAP default)


## DRAFT

Draft means you can edit data safely without saving it permanently until you confirm. 

Draft allows users to edit data temporarily and save it only when they activate it.

“Draft in SAP CAP works like Gmail.
When I write an email in Gmail and don’t send it, Gmail saves it as a draft.
That draft is not visible to the receiver.
Only when I click Send, the email becomes final and visible.

Similarly, in SAP CAP, when a user edits data, it is saved as a draft and not stored in the active table. Once the user clicks Activate, the draft is converted into active data, just like sending an email in Gmail

How to enable Draft (simple code)

@odata.draft.enabled
entity Orders {
  key ID : UUID;
  customerName : String;
  amount : Decimal;
}


Draft data in CAP is user-specific. Draft records are only visible to the user who created them. That’s why the same request may return data in one session and not in another

Drafts are visible only to the user who created them


--- cds add sample  (for ui project creation)

/odata/v4/order/Orders?$filter=(IsActiveEntity eq false)
## Namespaces


