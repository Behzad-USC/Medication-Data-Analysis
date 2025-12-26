## Overview
This project focuses on a Python script that processes and analyzes medication records stored in CSV files. The functions demonstrate practical use of dictionaries, sets, tuples and error handling to summarize patient medication data and extract meaningful statistics.

## Academic Context
This project was completed as part of DSCI 510 – Principles of Programming for Data Science at the University of Southern California. The assignment specification and starter code were provided by the course instructor. All implementation and logic are my own.

## Files
Medication-Data-Analysis.ipynb: Contains implementations of all required functions

## Implemented Functions
1. Process medication file(filename: str) <br>
This function reads a file where each line contains information in the format name,date,medication,dose separated by commas. <br>
Then process the file and return a dictionary where the key is the person’s name and the value is a set of unique medications that person has taken.


2. Medication stats with tuples(filename: str) <br>
This function processes the same file as in Function 1 but returns the data in a different format. Specifically, return a dictionary where the person is the key and the values are dictionaries with dates as keys and a list of the tuple of the medication and their dosage as their values.<br>
This view of the data can be useful for quickly checking when and what medications a person took on specific dates, providing a timeline of their medication history.

3. Max dose with error handling(filename: str) <br>
This function processes the same file but includes error handling using try, except, else, and finally. <br>
This function returns a dictionary where each key is a person’s name and the value is a list of tuples for each unique medication they have taken with:
- The name of the medication they have taken.
- The maximum dosage they have used of that medication.

Handle errors in the following ways:
* Using exception handling, if the file does not exist, return the string “Error: File not found.”
* Using exception handling, if the file format is incorrect (e.g., missing fields or incorrect dosage format), return the string “Error: Incorrect file format.”
* If no exceptions occur, return the max dose data as a dictionary.

4. Compare medication usage(name_1: str, name_2: str, filename: str) <br>
This function compares two people’s medication usage from the file and returns a set of medications that both people have taken, along with the medications that are unique to each individual.