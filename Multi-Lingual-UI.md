### View ###
The rendering of a view will be done in the following order:

1. Text Files

    If a text file exists, it will be loaded as the first layer.
2. Table
   
    Then, the corresponding table will be referenced for a base record. This base record will hold all properties, and no value will be null.
3. Secondary view layers
    
    The table will have the following columns:
    * Language
    * Base (Base Record)
    * Label
    * Importance (A Number)
   
    Depending on the user's language selection and the order of importance of the record, the consequent layers of view will be loaded. Only the changed values of columns will be stored. The rest will be stored as null.

***

#### Example: ####
* For DocType Account, there will be a text file, which is a JSON dict containing required specifications. This will be pulled first while rendering the view.
* Then from tabDoctype, it will fetch the base record for DocType Account which will have any changes made on the default text specifications.
* Then from tabDoctype, it will fetch the secondary records of DocType Account for, say, English language and render a view depending on the importance of the secondary record. The lower the importance value (just like rank), the later that specification is applied. The non changed values in secondary records are kept null.

***

### Implementation Stages ###
- DocView architecture using TDD
- DocView caching using localStorage
- Translations using Google Translate API

### DocView Architecture ###
- If a table (say tabDoctype) contains a column 'module', search for [path to the module]/doctype/[name]/[name].txt
- If file exists, import JSON dict from the file. This will form the set of base records on which customizations, if any, will be applied in order of importance. Then apply the [name] record over the JSON dict imported from the file.
- If file doesn't exists, then the [name] record forms the base record on which customizations, if any, will be applied in order of importance.
- While applying the layers of customization, the records maybe filtered according to any criteria/column (say language), and only those records with the required criteria will be applicable as customization layers and these will be applied in order of importance. This will allow, for a start, language based DocViews. Taken further, it can be used to create highly personalized views.


