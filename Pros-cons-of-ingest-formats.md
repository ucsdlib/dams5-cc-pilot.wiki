Excel:
* Pro:  
  * Powerful and familiar tool for editing and manipulating content
  * Doesn't have to be converted or exported as something else, it just is what is is
  * Supports "select a header" or value validation
* Con:  
  * Proprietary, sort of. https://msdn.microsoft.com/en-us/openspecifications/
  * ITD would have to adapt the tool to support Excel instead of csv
  * Have to be careful with importing data from other formats
  * Auto formatting
  * High resource usage
  * Cannot version control as easily, since it is 'binary' not text 


CSV:
* Pro:  
  * Non-proprietary format
  * Existing Ruby libraries for csv are robust
  * Can be exported from an Excel sheet and Google Sheets very cleanly (as long as you don't use Excel to export)
  * Easier to version control, as can be seen rendered on GitHub, can be diffed (including [GUI diffs](https://github.com/theodi/test-data/commit/9f391e6e35963b96aa0eed56c20ccd70f326e1f7) 
* Con:
  * Does not support "select a header" or value validation (we can work on the validation bit)
  * Adds steps to view/edit.  Viewing will probably be done in a spreadsheet which means importing and setting encoding rather than just clicking to open.