### DocLayer ###
The rendering of a view will be done in the following order:

1. Text Files

    If a text file exists, it will be loaded as the first layer.
2. Table
   
    Then, the corresponding table will be referenced for a base record. This base record will hold all properties, and no value will be null.
3. Secondary view layers
    
    The table will have the following columns:
    * Language
    * Base (Base record)
    * zIndex (A number signifying hierarchy of rendering)
   
    Depending on the user's language selection and the order of zIndex of the record, the consequent layers of view will be loaded. Only the changed values of columns will be stored. The rest will be stored as null.

***

#### Example: ####

* For DocType Account, there will be a text file, which is a JSON dict containing required specifications. This will be pulled first while rendering the view.
* Then from tabDoctype, it will fetch the base record for DocType Account which will have any changes made on the default text specifications.
* Then from tabDoctype, it will fetch the secondary records of DocType Account for, say, English language and render a view depending on the importance of the secondary record. The lower the importance value (just like rank), the later that specification is applied. The non changed values in secondary records are kept null.

## Design / Implementation

#### DocLayer - serverside (in doc.py)
   - make_layered method will add additional columns in the table to make it layerable
   - loading - load from files (if module exists), then from base sorted by zIndex
   - rendering only on client side (???)

#### Editing
   - if layer, then show full rendered layer upto that zIndex for editing
   - on saving, save diff with the previous rendered layer
   - new layer, assume zIndex=(max+1)
   - validate zIndex before saving (zIndex must be unique for each language)
   - load all individual records with zIndex and render dynamically onchange of zIndex

#### Rendering
   - based on `__base`, `__lang` and `__zIndex`
   - update in doclist.js (to merge dicts)
   - update sync (from server)

#### Global "Language" property
   - there will be a global default property `__lang`
   - based on `__lang`, layer will be rendered

#### UI (for editing a layered doc)
   - create new "Action", "Layers"
   - onclick, open dialog with options
      - language dropdown
      - input for zIndex

   - on save, if a record for the corresponding (language, zIndex) is not present, create it

#### Translations using Google Translate API
   - create "i18n" subfolder in the doc folder
   - install_language method
      - import .txt files for that record and language in the db


## Discussion

- If a table (say tabDoctype) contains a column 'module', search for [path to the module]/doctype/[name]/[name].txt
- If file exists, import JSON dict from the file. This will form the set of base records on which customizations, if any, will be applied in order of importance. Then apply the [name] record over the JSON dict imported from the file.
- If file doesn't exists, then the [name] record forms the base record on which customizations, if any, will be applied in order of importance.
- While applying the layers of customization, the records maybe filtered according to any criteria/column (say language), and only those records with the required criteria will be applicable as customization layers and these will be applied in order of importance. This will allow, for a start, language based DocViews. Taken further, it can be used to create highly personalized views.


