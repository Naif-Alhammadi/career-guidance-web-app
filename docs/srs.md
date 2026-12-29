# 02- Software Requirements Specification

## Project Name
AI Career Guidance and Job Matching System


## Purpose
To devlope a web application that helps users know what are the missing skills in a specific industry and have recommindations in which occupation their skills match.

## Target Users:
- Vistor
- Job Seeker
- Administrator


## Scope
- The System will provide the following services:
    - User Profile Management
        Create an account, login to an account, enter the qulification, skills, and experinces.

    - Career Guidance
        Analize user skills and suggest an occpuation using KNN (k-nearest-neighbor)

    - Skill Gap Analysis
        Compare between user skills with job skills.

    - Intelligent Job Matching
        finding an approprite job

    - Admin Dashboard
        managene jobs, majors, skills and system data


## Functional Requirments
- register a new account
- login and logout
- profile editing
- enter the qulifications and years of experince
- enter the skills
- enter the level for each skill
- suggest occpuation using KNN
- determine the missing skills
- display available jobs
- disply the simlarity of degree bewtenn users and jobs
- save results
- manage data in Admin dashbord


## Non-Functional Requirements
- Security
    The system shall store passwords using secure password hashing.

- Performance
    The system shall display recommendation results within a normal time.

- Maintainability
    The system shall separate application logic, using slim php.