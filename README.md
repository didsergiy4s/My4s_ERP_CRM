My4S

An open-source framework for building your own ERP, CRM, and other business applications.

My4S consists of two main parts:

Configurator — visually create and configure application metadata, directories, documents, registers, and other objects.
Enterprise — the working environment where users interact with applications created using the Configurator.

Both are designed primarily for mouse-driven interaction. The keyboard is mainly used to enter metadata names, attributes, and their values.

The Technology

HTML (Browser) + Node.js + Firebird

Both the client and server are written in JavaScript.

The core application logic is already implemented. You don't have to build the basic ERP/CRM infrastructure from scratch.

Modules can be extended with your own JavaScript code. And in the age of AI, why not let AI assistants help write at least some of those functions?

Who knows — someone might even build a messenger using My4S!

The skeleton is already there. Your job is to build the muscles.

Don't just read about My4S — try it!
Read this README.
Open Help4s_en.pdf — it contains detailed explanations and screenshots.
Download the demo from GitHub Releases.
Install it and experiment with the Configurator.

The demo includes preconfigured objects, documents, and registers. You can modify existing objects or create your own and see how My4S works in practice.

Explore it first. Then decide whether My4S is right for you.

- It is a freely distributed web application with open-source code.

- **Server side:** Node.js (currently Windows only)  
- **Database:** Firebird 3+. As of v2.0.0, we have switched to Firebird 5.x!
- **Administration:** Firebird Editor Pro  

My4S can be a great tool for small and medium-sized businesses, especially if you need a flexible and free ERP/CRM system.

---

## Features

1. **Finance and Accounting Management**  
   Configure registers for tracking income, expenses, and taxes.  
   Built-in balance sheets for budget analysis.

2. **Inventory Management**  
   Track goods, monitor stock levels, automate purchasing, and analyze sales.

3. **Customer and Sales Management**  
   Manage directories of contractors, document flow, automate invoicing, and analyze sales.

4. **Business Process Automation**  
   Create documents and registers to automate key processes — from payroll to task planning.

5. **Flexible Customization**  
   Add new modules and functions, expand reporting, and integrate with other services.
   
Overall, My4S is a ready-made startup that lacks only one thing: for someone to believe in the program.

Now I can clearly outline the system portrait for those looking for a solution:

Full accounting cycle: 

From a simple customer list (CRM) to complex warehouse (balance registers) and financial operations (accounting accounts).

Ready Frontend + Backend:

No need to design the Firebird database structure from scratch - the basic entities (directories, balance registers, information registers, documents) are already working.

Zero Cost: Powerful Enterprise-level tool, available as a free startup.


## And most importantly

In most cases, you will use the program as a ready‑made product (after configuring it in the configurator for your tasks).  
However, the logic — mathematics and other calculations — you will write yourself in custom modules and functions (or maybe AI will help you ������).

### How it works
- In My4S, everything is done so that you do not have to think about how to properly integrate your own code into the program.
- When creating metadata, reports and other objects in the Configuration, in the My4s folder in the directory of a specific database (mydb) - there is a folder `Myjsjs`,
   in it a hierarchy of folders with names corresponding to the objects is automatically created.
- In each final folder of the hierarchy there is always at least one file `myXX.js`.
This file is created automatically by the Configuration. It cannot be changed, because it contains a description of the object so that the program takes data from there, and does not
access the database every time.

### Adding your own modules
- You can place your own `*.js` modules in the same folder.  
- In the demo database, for example, there is a `my.js` file connected to the required document and executed in its context:
  ```html
  <script src="Myjsjs/DOCS/id_n__/my.js"></script>
Calling your functions:
Standard My4S modules already have reserved entry points for your functions:

js: if (typeof YY == "function") YY();
where YY is the name of your function.

To see all such places, run a global search for `== "function"`.

If that’s not enough, you can insert your own check line wherever needed.

Once your function is found, you can manipulate the program as you wish.

More details
For instructions on how to properly connect modules and functions, please refer to the Help_**.pdf lp file.

Why it's perfect for a beginner developer or startup:
Minimal "Time to Market": Instead of spending half a year designing tables and relationships for double-entry in SQL, a developer can deploy My4s and
in a week give the client a prototype that can already calculate balances and show the balance.
Low cost of error: Since the database is already ready and tested, the risk of making an error in balance calculations or accounting entries is minimal.

My4s is a specialized tool for developers that combines the properties of a framework and a Frontend Configuration. Unlike ready-made static programs,
this project is created as a flexible framework for building business automation systems.
Here are the key characteristics of the project:
1. Purpose and scope
   The project is focused on creating complex corporate solutions:
   ERP systems: Enterprise resource management.
   CRM systems: Customer and sales management.
   Accounting systems: Accounting and warehouse automation.
2. Technology stack
   My4s is based on proven technologies that ensure fast work with data:
   Node.js: Used as an execution environment for the server part.
   Firebird SQL: A reliable relational database that is often chosen for its stability and ease of administration in accounting systems.
   JavaScript: The main development language.
3. Project philosophy:  
   Total minimalism—what does this mean? The author wrote the entire code using plain JS, relying only on a single Node.exe server file and its native built-in functions from Node.js!
   The author of My4s refuses to rely on third-party developers who could disappear and leave behind code that breaks with the next Windows or Node.js update (learned from prior experience!).
   The software must keep working for years—even if the author can no longer support it!
 
   The main idea of ​​My4s is flexibility.
   This is not a "boxed" solution where the user is limited to the developer's functionality, namely the Configuration. It allows you to:
   Quickly create interfaces (Frontend) for specific business tasks.
   Scale the system depending on the needs of the project.
   Use open source code for free distribution and improvement by the community.
4. Accessibility
   The project is distributed as Open Source (open source software). Its distributions and source code can be found on GitHub, which makes it available
   to other programmers looking for a free and reliable base for their developments.
   This is a tool for those who want to have full control over the architecture of their accounting system without spending time writing basic interface elements from scratch.

## My4S features

After the release of Firebird 3.0 and higher, the restrictions on the size of the database  were significantly increased.
In fact, now everything depends only on the capabilities of the server (database up to 128 Tb and tables up to 64 Tb).
In this regard, I decided to make only one table for each object - documents, catalogs, information registers, and so on.
For the sake of understanding, let's consider only one table for now - directories (CATS). But how can each table accommodate dozens, or maybe hundreds of different directories of the type
nomenclature, contractors, etc.? Each table has standard columns (id, id_n, name, actual, cod ...), and for the remaining columns we will use the blob(memo) field.
And all other fields (columns), unique for each directory, we will write in a JSON-type string. I think experienced programmers have already understood my idea.
NoSQL has been around for a long time, and it is no wonder that reputable databases have begun to implement JSON.

                                Browser forms
Each table (directories, documents, balance registers, information registers, etc.) will have a single HTML code template with fixed standard data,
as well as a single-row HTML table template. Two tables are provided for documents: one for the document header (with one row),
the other for the tabular part (multi-row). This design eliminates the need for a form editor (IDE); it is enough to use a good
HTML code editor (for example, Visual Studio Code).
Before opening the form, the template will be dynamically updated for each specific metadata object, using data stored in blob fields or JS files.

                                Database optimization
The program is designed to minimize database access. Everything created in the Configuration is described by the properties of each metadata
and written to the blob of the table field. At the same time, this data is saved in a special JS file associated with a specific metadata.
When opening the metadata form, the data is not loaded from the database, but is connected via the SRC JS file. This file is updated with each change in metadata in the Configuration.
Such preparatory JS files significantly reduce database access time, since the program works with pre-loaded data.

The program supports:

• balance registers (simple and accounting, including a reference book of accounting accounts);

• write-off of cost using the average method (I have not yet described Fifo and Lifo - you can add them yourself);

•Turnover and balance sheet for both balance registers and accounting registers (with selections and saving settings);
    The Balance Sheet is a universal report for all balance registers. It does not require configuration in the Configurator,
    as it is already built into the Enterprise system and automatically adapts to the parameters of each register.

• Up to seven multi-line tables in one document.

                                Database recovery mechanism
A database recovery mechanism after a critical failure has been developed and successfully tested. Its essence is to restore the database exactly to the moment of failure.
Recovery process:
1. After creating a database backup archive, logging of all UPDATE and INSERT operations begins.
2. All SQL UPDATE and INSERT blocks that are passed to the Firebird driver are written to files inside the logs folder for each database separately, if you have several databases on your computer.
3. In case of a failure, the database is restored from the last backup archive.
4. Then, all saved files in the logs folder are processed in a loop and passed to Firebird for execution, thus restoring even the changes made in the configuration!!
Attention! So far, I have not inserted this mechanism into My4s. But in the logs folder there is a bec_res folder, which contains the necessary files with which you can restore the database.
In these files, you must correctly specify the paths as on your server, as well as correctly specify the password.
This will be possible only for experienced system administrators or programmers.

                                  Database Truncation Mechanism as of a Specific Date
If a database has been in operation for years and has grown significantly, a need arises to reduce its size. In My4s, this is fairly easy to do.
The balance tracking mechanism is organized in such a way that deleting documents up to a month-aligned (discrete monthly) date does not affect final balances.
Note: There is no built-in document deletion mechanism in the My4s user interface. A document can only be set to active (actual) or inactive, which affects register postings during its write operation.
However, you can delete documents directly in the Firebird DB:

•	Balances generated by documents will remain unchanged because they are stored in a separate table named BALANSE.

•	You can also delete related documents in the BALANSDOC table up to the same date.


                                Working with different time zones
It is now possible to work with clients in the database while being in different time zones.
Clients can be located in different countries or in one large country with several time zones.
How to store dates on the server?
We do this, the server, no matter what time zone it is in, is always tied to the zero zone of London (winter only!).
And for each client we always calculate the offset relative to London (timezoneOffset)
and when recording dates on the server we adjust the client's date to this Offset.
When receiving reports by date, again using Offset, we receive a report in the client's time zone!
By default, the program is configured to work in one time zone. In the Blob.js module, at the beginning, there is a variable: "let timezoneOffset = 0;". If you set this variable to 1,
then the program with different zones will start working!
Attention! timezoneOffset can only be set at the beginning of the database operation!!

                                Working with dates
In My4S I hardly use the built-in Firebird DATE type, and instead I use the date as a big number (BIGINT)
formed in JavaScript. All queries are formed in JavaScript modules — so why waste machine time converting a date from JavaScript to a Firebird date and back!
Although in the two tables DOCS and REGS I still use the DATE type in the DATEFB column (without time).
This is necessary for selections by date periods (day, week, month, quarter …). And Firebird already has built-in functions for working with dates!

                                Working with reports
In My4s, preparing reports is as simple as possible. There are two types of reports in the configurator. You can choose the type that suits you best.
There are also quick reports. You do not need a configurator to create and edit these reports - they are generated directly in the "Enterprise" system.
This feature allows each user (for example, an accountant) to independently create their own reports.
Of course, programmers must first teach them this.
You can learn more about creating reports in the Help_**.pdf file!

                                Let's summarize what was written above.

### The most interesting part: business opportunities
On My4S, you can build:
- SaaS systems for business.
- Industry-specific ERPs.
- CRM systems.
- Warehouse management software.
- Production management systems.
- Specialized accounting solutions.

And all of this without the need to build a technology core from scratch.

### I would articulate the philosophy of My4S as follows:

> My4S is a platform that enables you to build your own software products, rather than simply using those created by others.
>
> A free technological foundation for developers, entrepreneurs, and anyone looking to build their own information systems.
>
> Create. Develop. Use. Earn.

And one more point: I would not position My4S as a competitor to 1C, SAP, or other ERP systems.
Instead, I would position it as a platform for building alternatives to such systems.
My4S could become not just an application, but a foundation for creating other software products.

I understand that in some places the description may not be completely clear right away.
But this description is enough for you to decide whether you want to continue exploring My4s or not. First, read the Help_**.pdf file.
There are a lot of screens there. If you want to continue, then you first need to install the demo version and go through the description using specific examples.
The demo version includes pre-configured reference data, documents with predefined register movements, and other metadata. It is not intended to be a finished,
production-ready product; rather, it was created to showcase the capabilities of My4S.
You can create new metadata or edit existing items yourself, allowing you to truly experience how the system adapts to your needs.
You don’t need to worry about how to write data to Firebird—the system handles that for you automatically!
Then many things will become clearer.

@  I express my deep gratitude to the developers of Node.js, Firebird databases, Firebird Editor Pro, Visual Studio Code!


## Documentation

- ߓĠ[Help4s_en.pdf](Help4s_en.pdf) — English description  
- ߓĠ[Help4s_ua.pdf](Help4s_ua.pdf) — Ukrainian description  

⚙️ The file `Distrib_My4s_v2.zip` (available in [Releases](../../releases)) contains everything needed to build the program.  
Follow the instructions in the Help_**.pdf file.

---

## Contact

  Author: sergey2429@i.ua  

---

## ߒ֠Support
If this project helped you, please consider supporting it:
* **PayPal:** [Donate via PayPal](https://www.paypal.com/cgi-bin/webscr?cmd=_donations&business=sergey2429@i.ua&currency_code=USD)

* Для украины в гривнях карточка Ощад банка : 5167 8032 1042 4912

---

## License

MIT License — see the [LICENSE](LICENSE.md) file.
