Brief descriptions of the releases are provided here.

Future releases will contain only those files that have been modified compared to the current version! If you have not made any changes to previous versions, simply copy the `My4S` folder from the new version into your main `My4S` directory.
If you have already made changes, ensure that they are incorporated into the files of the new release; otherwise, you might overwrite your own work! You must not skip any releases.
Install them sequentially as they are released.

v1.0.1 – Changes to the file `…/My4s/cf/Short.htm`. A new type of constant has been added to the `ID_DB` table.
A constant must define its own value; this can be a number, a string, or a JSON string describing multiple parameters.
When using constants, you must take the data type into account and handle them accordingly!

v1.0.2 – Changes to the file `…/My4s/cf/METADATA.htm`.
The `ID_DB` table now supports filtering by type.

v1.0.3 – Changes to the file `…/My4s/js/Blob.js`.
Clients can now work with the database while located in different time zones—whether across different countries or within a single country that spans multiple time zones.
How are dates stored on the server? The server is always anchored to the zero time zone (London, standard time only!), regardless of its actual physical location.
For each client, an offset relative to London (`timezoneOffset`) is calculated; when dates are written to the server, the client's date is adjusted based on this offset.
When generating reports based on dates, this offset is also used to normalize the data to the client's time zone! By default, the program is configured to operate within a single time zone. At the very beginning of the `Blob.js` module, there is a variable: `let timezoneOffset = 0;`.
Setting this value to 1 switches the program to multi-time-zone mode!
Attention!
This constant cannot be changed while the program is running. This configuration must be set at the very beginning of the My4S implementation process!
All versions, from v1.0.1 to v1.0.3, are included in a single ZIP archive: `My4S_v1.0.3.zip`.

v1.0.5 – Changes made to the following files: `DOCS_jrn.htm`, `DOCS_db.htm`, `All_db.js`, `All_dbdoc.js`, `print.js`, `Blob.js`, `All_cfcf.js`, `All_dball.js`, `MyBase.json`, and `MyDB.js`. Several minor bugs have been fixed.
It is now possible to prepare templates (layouts) using Excel (`.xlsx`).
While layouts can certainly be created using HTML (by default, My4S generates reports based on tabular sections almost automatically, though this is not always sufficient), complex report layouts—such as invoices—often require more sophisticated formatting.
Creating such a layout in HTML takes significantly longer than building an equivalent report in Excel.
Information on working with Excel can be found in the `Help.PDF` file, under the "Excel" section.

v1.0.6 - Changes made to the following files: print.js, MyDB.js, MyMETADATA.js, MyComand.js, and MySelect.js. Several minor bugs have been fixed. The logic for PDF printing has been improved.
___________________________________________________________________________________________________________________________________________

Attention!! Starting with version v1.0.7, new releases will be available via a Google Drive link.

v1.0.7 - This version includes the complete My4S folder.
If you are just starting to use the program, you can simply replace your existing My4S folder with the version from this release!
For those already using the program, it is sufficient to replace the following files: Start4s.js, ..mydb\db\index.js, ..node_modules\MyPassw.js, and ..mydb3\db\index.js.
___________________________________________________________________________________________________________________________________________

v1.0.8 - This version features improvements to ODBC driver integration and significantly increased performance.
Support for Firebird is included; please refer to the documentation for details.

This version includes the complete My4S folder.
If you are just starting to use the program, you can simply replace your My4S folder with the version from this release!

For existing users, it is sufficient to replace the following files: Start4s.js, MySelect3.js, MyComand3.js, as well as the following files located in the ..node_modules\ directory: MyDB.js, MyMETADATA.js, and MyGetSelect.js.

___________________________________________________________________________________________________________________________________________
___________________________________________________________________________________________________________________________________________
Attention!!
The system has been migrated from Firebird 3.x to Firebird 5.x. The backup and restore process was completed successfully, with no issues encountered!
If you are new to this project, please consult the provided documentation. If you already have existing projects based on Firebird 3,
perform a backup, install the latest version of Firebird 5.x (https://www.firebirdsql.org/en/firebird-5-0-4/),
and then restore your data in Firebird 5.x — you shouldn't encounter any issues! When installing version v2.0.0 (the Distrib_My4s_v2.zip distribution),
please be careful not to accidentally overwrite any data you already have!
___________________________________________________________________________________________________________________________________________
___________________________________________________________________________________________________________________________________________


v2.0.0 – This version includes the complete "My4S" folder, which can be obtained from the v2.0.0 release. Many new features have been added, and
minor bugs have been fixed. Please refer to the documentation (Help4s_en.pdf) for a step-by-step guide on how to launch the demo version of the program!
