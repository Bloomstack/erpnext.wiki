```
DocType = { The DocType where you want to use this }
Module = { Module of given DocType }
Standard = No
Print Format Type = Server
Name: { DocType } - Standard With Columns
```

##### HTML
```
{% if doc.fname and doc.tname and doc.table_print_templates and doc.table_print_templates.get(doc.fname) -%}
{% if doc.set("table_print_templates", {doc.tname: doc.table_print_templates.get(doc.tname)}) %}{% endif %}
{% endif %}
{% include "templates/print_formats/standard.html" %}
```