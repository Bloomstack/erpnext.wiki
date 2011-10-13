## Objective:
To maintain and run patches in the current/all databases. 

## Design:
* Patches will be maintained in **_erpnext/patches_** directory
* Each patch will be separate **_*.py_** file and can be submitted with any name
* There will be a **_patch_handler.py_** file in **_lib/py/webnotes/modules_** which will run patch file (single / multiple / all pending patches)
* Applied patch will be maintained in a table **_`tabPatch Log`_** in the corresponding database
* While running patches, the logged-in users will get a message to wait until the patch is applied in that account
* Patch will be applied through push patch only, no more issues in login time.
* There will a **_push_patch.py_** file to run patches in all accounts