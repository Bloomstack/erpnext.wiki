### Preamble

ERPNext is built on wnframework, a Python based, meta-data driven framework. The framework implements its own object-relational model (ORM) and provides a rich client interface based on Javascript. 

### Concepts

Base model in ERPNext is called a `DocType`. A `DocType` represents a database table, a web form and a controller to execute business logic. In classical MVC terms it is all three model, view and controller to an extent.

`DocType` objects have `DocField`s that are properties of the model.

### Client-Server Setup

An ERPNext setup contains 2 repositories [erpnext](/webnotes/erpnext) and [wnframework](/webnotes/wnframework). In the main folder of the erpnext setup there are 3 folders:

```
+ lib
+ app
+ public
```

The public folder is served on the web.

All web pages are served by `public/web.py` and all data requests are served by `public/server.py`

#### Requests

This section will explain how requests are handled by server.py and whitelisting

### Creating / Editing DocTypes

Open doctype
Set fields

#### How are DocTypes Saved?

Explain application directory structure

#### Adding server events

Explain main events

### Making Pages

#### Creating a new page

Explain page, directory structure, how js files are used

#### Calling server methods

Explain wn.call and whitelisting

### Framework Client Development

#### File Build

#### Boot

#### Form

#### Calls

#### Model

#### Reports

### Deployment

#### wnf.py command line