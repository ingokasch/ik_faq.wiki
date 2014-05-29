# How to use it
### 1. Category
Use the **List tool** on the FAQ sysfolder and create a new record of typo **Category** (in the section *FAQ - Frequently Asked Questions // Ingo Kasch*)

Your category needs a title and can have one, multiple or no images related to it.
If you have created any answere/question entries, you are able to relate them to the category using the **Entries** tab.

The following fields are available:

Fieldname        |Tab           | Function
------------- |-------------| -----
Title      | General | Title of the category
Images      | General      |  Images related to the category

### 2. Entry (answers/questions)
Use the **List tool** on the FAQ sysfolder and create a new record of typo **Entry** (in the section *FAQ - Frequently Asked Questions // Ingo Kasch*)

The following fields are available:

Fieldname        |Tab           | Function
------------- |-------------| -----
Title      | General | Used as identifier in the select box in a category
Question      | Question      |  Text of your question (RTE)
Images | Question      |    Images related to the question
Answere      | Answere      |  Text of your answere (RTE)
Images | Answere      |    Images related to the answere
Links      | Links      |  Links related to the answere (TYPE: Link)
Categories      | Categories      |  Categories in which the entry is listed

### 3. Links
Use the **List tool** on the FAQ sysfolder and create a new record of typo **Link** (in the section *FAQ - Frequently Asked Questions // Ingo Kasch*)

The following fields are available:

Fieldname        |Tab           | Function
------------- |-------------| -----
Name      | General | Used as identifier in the select box in an entry
Href      | General      |  The URL
Target | General      |    Dropdown to choose where/how the link should be opened (<a  **target="{valueOfTarget}"**...)
Entries | Entries      |    Images related to the question

### 4. Plugins (Frontend)
The Extension comes with 2 plugins **FAQ - Category navigation** and **FAQ - Show category entries**.

Plugin        |Function
------------- |-------------
FAQ - Category navigation      | Renders a navigation of all categories
FAQ - Show category entries      | Displays all entries for a selected category

To use a plugin choose the **Page tool** and select a page from your page tree. Add a new record of type **General Plugin** (found under the *Plugins* tab).

In the new record go to the tab *Plugin* and choose one of the two plugins in the dropdown list.
Repeat the same step for the second plugin.

DONE! Make sure to clear your TYPO3 Caches now and preview your page in the frontend :) 
