
In a folder I specify, are a number of PDF documents representing bank statements.  

## Goal 
I need these organised, such that

* the filename of each PDF is standardised and logical
* each PDF is organised into the right folder

## Assumptions

1. no requirement for collision handling of multi-PDF statements

1. narrow account type list is intentional for simplicity.

## Ground-Rules & Conventions

### Be non-destructive
do not delete, rename, modify or move any file in the source folder.  The only permitted operation is copy! This process must be non-destructive.

### File Naming convention

{statementStartDate}-{institution}-{accountType}-{accountNumberLast4DigitsOnly}.pdf

#### Account type

For simplicity, {accountType} should be limited to these values

1. creditcard
1. homeloan
1. savings


#### Date format

Always use the {YYYYMMDD} date format.   

#### Institution name 

##### Use the ASX stock ticker where possible
For brevity in the filename, we want to use a short name for the institution name.   A workable convention is to, where possible, use the ASX stock ticker code.    Many of these are listed here - https://www.listcorp.com/asx/sectors/financials/banks

Examples:

**Institution:** Commonwealth Bank  
**short name:** CBA

**Institution:** National Australia Bank
**short name:** NAB

**Institution:** Westpac
**short name:** WBC


##### Fallback

At times the ASX-convention won't work, for various reasons:

1. unavailable (many Neo banks and credit unions aren't listed.   Some banks such as Bank of Melbourne aren't listed because they are subsidiaries of listed parent companies, e.g Westpac)
2. inadequatly descriptive (e.g MQG for Macquarie Bank)

In this situation, the fallback is to use the list below.

**Institution:** UP
**short name:** UPP

**Institution:** Bank of Australia
**short name:** AUS

**Institution:** Beyond Bank
**short name:** BEY

**Institution:** Macquare Bank
**short name:** MAC

**Institution:** Bank of Melbourne
**short name:** BOM


## Steps 

1. **provide a PDF count.** Give the user a count of how many PDF files are in the source folder.  This will help with reconciling with the log file at the end. 

1. ask where the source folder is. We'll refer to this as `source_path`

1. ask where the destination folder is.  We'll refer to this as `destination_path`

1. For each PDF in `source_path`, follow these steps

	- **confirm document is a bank statement.** if the document does not appear to be a bank statement, discontinue any remaining steps.

	- **avoid duplicates.** there may be duplicate statements in the `source_path`.   Try to identify duplicates and log this when it happens.      

	- **copy the file and file-it by year.** copy the file and save it in its corresponding year folder. For example: if the statement start date is 2024, it goes in the `2024` sub-folder of `destination_path`. 

	- **rename the file.** rename the copied file using the File Naming Convention defined in this document.

1. notify the user with a log of events and outcomes
