# Proposal to improve pmake --quickstart

The current --quickstart is a very naive way of creating a build environment suitable for pmake to build a project. Currently all files are (recursively as option) searched and ordered per folder. Once that is done, all files per folder are parsed and written to a PMake.txt file. Found files are not clustered into one pmake call, but rather for each entry an API call is written. This leads for instance for include files to duplicate calls and for units one line is added each time. This proposal is about improving the generation of PMake.txt and adding additional functionality such as adding calls to `add_subdirectory` and `install`.

## General outline

In general the idea is to scan the source folder starting from the base directory as it is the case now, but making a more thourough analysis by traversing the source tree in reverse. This means that starting from the most deep nested source files the PMake definitions are being created in memory. Items are being added as required. The items that are being tracked are;

- units
- executables/dynamic libraries
- include files
- subdirectories
- install targets
- test files

Once the whole source tree is traversed and all relevant data is stored, all PMake files are saved to their respective locations.

## PMake data structure

All parsed data is stored in one big datastructure that contains all data that needs to be written to PMake.txt files.  The datastructure contains different information. By definition there is one package name defined per folder.

````
ITM_type = (itLibrary, itExecutable, itInclude, itSubDirectory, itInstall, itTest);

pmkItem = record
    next, prev: pointer;
    vtype: ITM_type ;
    name: shortstring;
    case word of
      itLibrary:      (srcfile    : string;
		       depends    : string);
      itExecutable:   (executable : string;
		       srcfile    : string;
		       depends    : string);
      itInclude:      (directory  : string);
      itSubDirectory: (directory  : string);
      itInstall:      (directory  : string;
		       destination: string; 
		       pattern    : string;
		       depends    : string);
      itTest:         (executable : string;
		       srcfile    : string;
		       depends    : string;
		       description: string);
end;

pmkfile = record
    next, prev: pointer;
    directory : shortstring;
    pkgname   : shortstring;
    library   : PMK_ListBase;
    executable: PMK_ListBase;
    include   : PMK_ListBase;
    subdir    : PMK_ListBase;
    install   : PMK_ListBase;
    test      : PMK_ListBase;
end;
````

## General procedure

- search all folders (excluding the callee folder) starting from the base folder supplied
- for each folder do the following in this order;
    - create a `pmkfile` variable and add to the list
    - search all files according the following file extensions: `*.pp; *.pas; *.inc`
    - any found include file is added to the `pmkfile`
    - any found unit file is added to the `pmkfile`
    - any found executable file is added to the `pmkfile`
    - any found dynamic library file is added to the `pmkfile`
    - depending on the folder name (eg `test`) the executable is added as test to the `pmkfile`
    - depending on the user selection, executables are added to as install target to the `pmkfile`
    - if a previous `pmkfile` definition is found (and any entry above was made, and this folder is a subfolder of the previous definition) then add the `add_subdirectory` command to this previous definition
    - proceed to the next folder in the tree
- once done then traverse the `pmkfiles` variable and output each `PMake.txt` file accordingly, however do the following for the `PMake.txt` in the base folder
  - write `compiler_minimum_required`
  - write `project`

## Out of scope work

- Dependencies are on libraries are not attempted to be resolved. One could add this later, but requires a full resolution of all unit dependecies in all units. Unit names not possible to be resolved from within the project are just skipped.