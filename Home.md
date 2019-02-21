# Introduction
Keyfile Corporation was one of the companies back in the 1990's that sold document management software. They are long defunct, but their website is available on wayback.org ([http://www.keyfile.com](https://web.archive.org/web/20180806111914/http://keyfile.com/)). One of the things they sold was:

> Keyfile Document Management and Workflow Software lets you handle many different forms of information: paper, fax, e-mail, word processor files, scanned photographs -- even voice and video -- more efficiently and cost effectively. Create workflows that determine -- and monitor in real time -- how documents are created, updated, reviewed and used.

A number of companies bought in back in the day, and glibly digitized millions of paper documents with the Keyfile software. All of these pages were stored in a proprietary flat file database, and as long as you had their software, it was a fairly decent system. 

20+ years later, we've got problems. The company doesn't exist anymore. There haven't been new versions of the software for years. The existing software is not supported on any current OS. The data stored in their proprietary database is only accessible through their software which has to be carefully maintained by knowledgeable IT staff on ancient versions of Windows that are also no longer supported.

This project is a customer-specific reverse engineering of the Keyfile database. The ruby code published here understands the keyfile binary data and can decode/extract documents from it. It's not perfect, but it was used to successfully extract ~2.5M pages of data for one entity, and the code is offered here under the GPL as a base from which to work, should anyone else have a need.

The project consists of a ruby gem, a handful of ruby utilities, and a library of code the utilities use, and which could form the building blocks for additional extractions. In addition, an edited version of the development log is provided for additional background.

# Utilities
**Prerequisites:** For ideal performance, a recent version of jRuby is recommended. jRuby is capable of true multithreading, and when dealing with millions of files, performance is an issue. While the software should work under your stock ruby, unless you're dealing with a very small database, any extraction of data will take forever. For example, on a particular dataset, system ruby took 8+ hours. jRuby took less than 3.

### diff
> use to subtract one index file from another

### pf
> extract a folder of documents creating a pile of files organized by date without regard to structure. Multi-page documents are kept together, but there is no other structure. Documents are extracted and organized in a date-based folder structure

### pm
> Extract a top level metadata file and everything under it. Document organization is preserved

### ex
> Extract everything referenced by the passed index file. 

### sherlock 
> A general purpose utility for doing a number of things
> * decoding single metadata or index files (same as pm above)
> * filter various Keyfile types from an indiscriminate list of files
> * search a folder of Keyfile data for files containing a particular byte pattern (produces a list)
> * Make a list of every keyfile document in a particular folder (this is how we get index files referenced above)
> * verify that all the files listed in an index file actually exist


# Source Code
Click for [a high-level description of the source code](https://github.com/AdventistMediaMinistries/KeyfilePaperlessDocumentStorageExtraction/wiki/Source-Code) and it's objects.