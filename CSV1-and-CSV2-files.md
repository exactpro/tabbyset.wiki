The following content explains CSV1 and CSV2 files format on the high-level. This means that knowing the content of this file is enough for reading CSV2 files, but not always enough for writing CSV1 and CSV2 files.

## Overview

CSV2 file stores the list of test cases like CSV1 files (comparison with CSV1 format is unavoidable, as there are too many similarities between them). 

Key difference is the scope of application: 
- CSV1 files store test cases with the **inputs** for a SUT, 
- CSV2 files store test cases with the **inputs and outputs** of a SUT

Technically, these file formats can replace each other.

## CSV1 Briefly

CSV1 is a very similar format, it will be easier to associate CSV2 with the previous knowledge.

First of all, any proprietary Exactpro CSV<number> format is just an idea on how to put several tables with metadata to a single table. Remember, that world-known CSV is a simple format to store 1 table in a file.

![image](https://github.com/user-attachments/assets/7af4e5da-79c9-450c-abed-e7a20c682757)

In CSV1 each test case contains:

- Row with beginning label in the first cell  
- Row with the test case name in the first cell  
- Row with the symbol of instrument used in the test case in the first cell  
- Row with the test case description in the first cell (can be empty)  
- Row with the columns for steps in the test case  
- Sequence of rows representing the sequence of steps of the test case  
- Row with the closing label in the first cell

## High-level structure

![image](https://github.com/user-attachments/assets/0eba0e1c-3708-4d07-b867-f5a2aea61a1b)

It is simpler to understand what is NOT like in CSV1:

1. On the top of the file, outside all test cases we must write a row with global columns (more details in the section regarding CSV2 columns)  
2. Test case doesn’t have cells for Symbol and Description  
3. The name of the test case is stored in the same cell with the beginning label. Beginning label is in the first cell, like in CSV1. Test case name is in the second cell.

## Global and local columns

In CSV2 global and local columns are connected and have some specific.
1. Global columns are the union of columns of all local columns of all test cases in the file.
   ![image](https://github.com/user-attachments/assets/1fdbd49f-d49e-4558-a93b-1c8a2058a2f9)
2. Order of local columns must be the same as the order of global columns.
   ![image](https://github.com/user-attachments/assets/c0a6bdd4-d372-4707-b444-46f9cbc1e6d7)
3. If some global column doesn't exist in local columns, the name of this local column should be empty. Local columns must still take place to save mapping to global columns.
   ![image](https://github.com/user-attachments/assets/9d3aad1f-715c-48fb-ad05-aec6e7ac4084)

## Multiheader variation

Sometimes there are too many columns for different categories of steps. These columns are united first of all in local columns, and then in global columns. In general spreadsheet software is limited to some number of columns in the table. To solve this issue multiheader approach is implemented.

### Multiheader CSV2 high-level structure

![image](https://github.com/user-attachments/assets/89ba5931-bb13-47e3-8bce-3e0e2dca51eb)

Differences from classic CSV2:

1. On top of the file there is a sequence of columns definitions (more details further) for different categories of steps instead of a single row with global columns.  
2. Test cases don’t have local columns.

### Multiheader CSV2 columns

In the default implementation test case steps are messages categorized by message type (eg NewOrderSingle).

![image](https://github.com/user-attachments/assets/6e01489d-085a-4548-8331-0806404fdff5)

Columns definition must have the following elements except the columns itself:
1. Cell `#messagetype:<type of message>` (eg `#messagetype:NewOrderSingle`). It can be placed anywhere within actual columns. It is required to have a link from a specific step to the columns it uses. The most comfortable place for it is one of the first columns and close to the column defining the step’s category (eg after `MessageType`).
2. Tail of 2 cells after the actual columns. These columns are not used by the rows.
   1. First cell in tail is always `HeaderDefinition`
   2. Second cell in tail corresponds to the pattern `HeaderDefinitionMessageTypes:<type of message>` (eg `HeaderDefinitionMessageTypes:NewOrderSingle`)

`<type of message>` in all places of column definition obviously should be the same in the scope of a row.

### Multiheader CSV2 step

![image](https://github.com/user-attachments/assets/a18f343c-8db9-4036-80bf-1cd1801967d6)

Steps are the common CSV rows, but there should be 1 value for linking to the columns.

Also, as mentioned above, there should not be values for the columns definition tail.

### CSV2 multiheader customization

It is possible that we will not always have steps as messages categorized by the trading message types. That’s why it is possible to customize some details of multiheaders in tabbyset. However, the configuration used for examples above is used by default.

![image](https://github.com/user-attachments/assets/98aa9608-a769-4212-8faf-b145033366b3)

## Artifacts

1. Whiteboard with the schemas: [Excalidraw](https://excalidraw.com/#json=gwCC5gDhffmT-Lz_HgTW9,SrPP3uqAEzqcO3HB6QfbEw) 





