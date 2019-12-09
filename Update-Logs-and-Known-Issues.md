## Known Issues
1. temporary file such as ~$worddata.xlsm will also be considered as a valid input file.

## Update History
### December 4th, 2019
- now the app will be able to use Mongodb for result recording
- add an interactive user interface in the console
- cleaned the code again.

### November 21st, 2019
- house cleaning. prepare for future development

### August 17th, 2019
- House cleaning

### August 18th, 2019
- fixed a bug that XLSXHandler cannot get the right fullName and skill columns

### August 14th, 2019
- now the program will find all .xslm files under the resources folder.
- now you will see more prompts and know what's going on in the program. this also helps to debug.

### August 9th, 2019
- now the tfidf calculation should be working
- Known Issue: HashMap dict_skill_fullNames is not correctly generated. the fullNames list is never updated when key exists. (Solved)

### August 7th, 2019
- every part are ready except tfidf calculation 
- cuz this is the first version, all parts are hardcoded. 
- the database is not used, ignore database error for now.
- Thank you for your patience:)