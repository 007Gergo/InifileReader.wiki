This is a basic inifile reder that reads out the value from the given files and prints out to the consol.
Then waits until the content of the file changed, and print out the inifile.

# Usage: 
iniReader.exe inifile

# Basic workflow
1. Read in the inifile
2. print the elements of the inifile to console
3. if the inifile change read it in again.
4. print the elements of the inifile to console

# Projects:
## iIniFileReader
Contains the interface classes for an inini file reader.
### * iIniItem
Interface to a key value pair.
### * iIniSection
Interface to  a section that contains the iIniItems
### * iIniFileReader
Interface to  a ini file reader 
### * iChainedIniItem
Interface to chaining iniIItems
### * iChainedIniSection
Interface to chaining sectons

## iniFileReader
Contains one implementation of a reader
### * iniItem
Implementation of a iniItem element as key value pair as a string.
### * iniSection
Implementation of a iniSection that contains iIniItems
### * iniFileReader
Basic file reader thet can read a file in and store theyer content.
### * chainedIniItem
Simply class containig only a pointer to an iIniItem and a pointer to the next element. next == nullptr indicates the end of the chain. 
### * chainedIniSection
Simply class containig only a pointer to an iIniSection and a pointer to the next element. next == nullptr indicates the end of the chain.

## niFileReader
Contains the main function

#Remarks / Limitations:
* A key withouth section is added to the not named sections. 
* Empty lines, or lines with only withespase characters are skipped.
* Lines beginnning with ';' are comments and are skipped.
* extra characters after a section name are not allowed.
* Sections with the same name are merged
* Section Key and Value can be null. Empty names and null values handled as the same.
* Keys in a section are not unique. find() find the first one.
* For the solution we doesn't need to check the type of the values. Therfor only strings are supported.
* Key and Section order is the same as in the inififile. Changing the order will dected as a change. Using std::sets insted of the chained.. class can solve this.