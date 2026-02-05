# DS 594 Project Document Template

## About this Repository

This repository should be used as a template for DS594 projects.  It contains sample files in the `analysis`, `sql` and `visualization` folders.  The `utils` folder contains a key file for BigQuery, a DBeaver project configuration for BigQuery and a `requirements.txt` file for installing libraries needed to connect to BigQuery from Python.

Once the template is used to build a new project repository, files may be added as needed, but should have a prefix that identifies the user story associated with it.

Project repositories can be cloned from the remote with the command
```
git clone <url for git repository>
```
Once cloned, students should create and checkout a new branch for their individual work.
```
git create branch <your username>
git checkout branch <your username>
```
As students complete tasks, they should push their branch to the remote repository so that it can be reviewed and merged with the main branch.
```
git pull
git add .
git commit -m "<task name: commit comment>"
git push
```
Use this markdown [cheat sheet](https://www.markdownguide.org/cheat-sheet) to learn how to write markdown documents.

## Project Overview

Provide an overview of the project, including the client and their overall objective.  This may be pulled from the project description.

### A. Team:

List each team member, along with each individual at the client that will be participating.

| Name | Role | Email Address |
| ----------- | ----------- | ----------- |
| Student 1 | Student | student1@bu.edu |
| Client 1 | Business Manager | client1@client.com |

### B. User Stories:

List each of the user stories that have been written for this project

**Example:**

*As an event planner I would like to know the number of registered and expected attendees for an upcoming event so that I can take actions to maximize attendance.*

### C. Proposed Solutions:

Provide the proposed solution for each user story.  Include dashboard sketches for each user story as necessary.

![alt text](sketch.png)

### D. Tools:

List all the tools that you plan to use in this project.  Include data visualization (i.e. Tableau, PowerBI, etc.), database (i.e. BigQuery) and data prep tools (i.e. Python, DBT, SQL, etc.) 

1. Tool 1
2. Tool 2

### E. Data Sources:

List all the data sources that you plan to use for this project.  Indicate the format of these data sources (csv, json, database).  Add a link to the data source if possible.

| Source | Type | Description |
| ----------- | ----------- | ----------- |
| [dataset 1](https://www.example.com) | csv | This dataset includes... |
| dataset 2 | BigQuery | This dataset includes... |

### F. Data Preparation:

Indicate how you prepared the data for the data visualization.  Include links to SQL or Python files in this repository. 

### G. Color Palette:

Provide the HEX codes for your selected color palette:

* #f8961f
* #092855
* #2266c8
* #823329
* #7fc8f8

### H. Final Deliverable:

Provide links to files or web pages of your final deliverable.  Explain the choices you made about color, labels, pre-attentive attribues, layout and design.

### I. User Guide:

Provide a brief outline for how a user can access and interact with your visualization
