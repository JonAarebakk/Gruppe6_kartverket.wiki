![Kartverket Logo](https://www.kartverket.no/public/images/logo/kartverket-logo-large.svg)

# Project Title and Description: Functional crowd-sourcing solution for Kartverket

The main goal of this project is to design and develop a functional crowd-sourcing solution for Kartverket. The solution is expected to leverage crowd-sourced information from the public to address gaps and errors in geographic map data. There are multiple requirements for the end product, concerning both functional and technical aspects. The solution’s functionality concerns the two major target-groups, general users and Kartverket’s caseworkers, and their respective tasks. 

# Use Scenarios

## User: 
Users are able to submit case request related to mapping services, either by logging in or anonymously, by providing relevant information and a phone number for status updates.

## Caseworker: 
A caseworker manages and processes cases within an organization, ensuring they are appropriately sorted, completed, and archived while facilitating communication with users for updates and information. 

# Security and Authorization
Appropriate authorization levels for each user type. Normal User can only see the cases sendt inn by the user when the user is logged inn, while Admin can see all caserecords. Strong encryption methods for the security of sensitive data. Tokens, etc. SECURITY RISK: Users are stored in Users table as well as in AspNetUsers table. Password is unHashed in the Users table.

## Developable and Expandable Structure
The project can be developed and expanded to address future needs. As it is open source, it allows for customization to fit the specific requirements of the company.


