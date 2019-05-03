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


## iniFileReader
Contains one implementation of a reader
### * iniItem
Implementation of a iniItem element as key value pair as a string.
### * iniSection
Implementation of a iniSection that contains iIniItems
### * iniFileReader
Basic file reader thet can read a file in and store theyer content.

## niFileReader
Contains the main function

#Remarks / Limitations:
* A key withouth section is added to the not named sections. 
* Empty lines, or lines with only withespase characters are skipped.
* Lines beginnning with ';' are comments and are skipped.
* extra characters after a section name are not allowed.
* Sections with the same name are merged
* Keys in a section are not unique. find() find the first one.
* For the solution we doesn't need to check the type of the values. Therfor only strings are supported.
* Sections and Keys are sorted.
