### Preamble

ERPNext is built on wnframework, a Python based, meta-data driven framework. The framework implements its own object-relational model (ORM) and provides a rich client interface based on Javascript. 

To develop on ERPNext, you must have a basic understanding of how web applications and client-server architectures work. On the server-side, requests are handled by Python modules via CGI. So each request is a new thread and there is no state preservation on the server. Session data is stored in memcached server.

WNFramework also has way you metadata is defined, called a `DocType`. Everything object in the system like a Customer or Journal Voucher is a `DocType`.

Overall, be prepared for a slight learning curve. A lot of the inner code / design is not very elegant and you might encounter spaghetti at certain places. We are working to reduce all of that.

## Meta data

Base model in ERPNext is called a `DocType`. A `DocType` represents a database table, a web form and a controller to execute business logic. In classical MVC terms it is all three model, view and controller to an extent.

`DocType` objects have `DocField`s that are properties of the model.

## Client-Server Setup

An ERPNext setup contains 2 repositories [erpnext](/webnotes/erpnext) and [wnframework](/webnotes/wnframework). In the main folder of the erpnext setup there are 3 folders:

```
+ lib
+ app
+ public
```

The public folder is served on the web.

All web pages are served by `public/web.py` and all data requests are served by `public/server.py`

The server-side libraries are in `lib/webnotes` and client-side libraries are in `lib/public/wn` folders.

### Requests & Routings

There are 2 types of requests, requests for web pages (when the user is not logged in) and data requests when the user is logged in. Let us see data requests:

All data requests are made on `public/server.py`. The method and parameters are passed as form parameters. 

The `cmd` paramter represents the python method to be executed. This is the "routing" used in ERPNext. To make a method discoverable, use the `@webnotes.whitelist()` decorator to whitelist a particular method to be accessible by the web.

For example, the request:

```
server.py?cmd=accounts.utils.get_account&account_name=Test
```

will call the `get_account` method in `app/accounts/utils.py`. The return to that will be sent as a JSON object

```
{"message": "returned by get_account", "server_messages":"Any popup messages to be displayed", "exc": "Any exceptions encountered"}
```

Once the control is passed on to the method, the response is sent back via JSON.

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