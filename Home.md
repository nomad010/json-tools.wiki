Welcome to the json-tools wiki!

Tools that I'd like to write:

JSON linter
===========
  
Given a JSON blob, you can optionally verify some qualities about it fast.
  * All lists are homogeneous.
  * Syntax correct.
  * Fields aren't null.
  * Keys are unique in dictionaries.
  * Schema validation?

JSON differ
===========
  
Given two JSON blobs it prints a 'patch' of the two structures.
   * Need to note two different types of differences: Structural and value
   * The structural difference is when we have a list in one blob and an object in another, for instance.
   * The value difference is when we have two strings with different contents.

Idea: If called on a file and a stream we index the file first to speed up searches in the stream. If called on two files, we index the smallest of them.
 
JSON patcher
============

This complements the differ above. 
  
