This file contains rough data that are discovered during the pre-design phase. Main part is after the ======== line.

# Systems with Features/Functions:
    01)Invoice Management:
        a. Creating Invoice
        b. Saving Invoice
        c. Editing Invoice
        d. Deleting Invoice
        e. Printing Invoice
        f. E-mailing Invoice
        g. Download Invoice as Documents

    02)Quotation Management:
        a. Creating Quotations
        b. Saving Quotations
        c. Editing Quotations
        d. Deleting Quotation
        e. Printing Quotations
        f. E-mailing Quotations
        g. Download Quotations as Documents

    03)Invoice/Quotation Templates Management:
        a. Creating Invoice Templates 
        b. Saving Invoice Templates
        c. Editing Invoice Templates
        d. Deleting Invoice Templates

    04)Reports Management:
        a. Generating Reports
        b. Printing Reports
        c. E-mailing Reports
        d. Download Reports as Documents

    05)Products Management:
        a. Products Entry
        b. Products Edit
        c. Products Delete

    06)Customer Management:
        a. Customers Entry
        b. Customers Edit
        c. Customers Delete

    07)System User Management
        a. Registering Users
        b. Editing User profile
        c. Deleting Users

    08)Login
        a. Login
        b. Logout
        c. Password Recovery


        29. Email Massaging
        30. Business Info (Entry/Save/Edit)
        34. Changing other Application Settings
        35. Calender and Scheduling




==============================================================================================================================================================

# System Description:

        ## Invoice Management System
                      Version-0.1

            We are developing a web based invoice and quotation processing/management application. With this application users will be a
            able to Create/Generate new Invoices and Quotations, save them and send them via email, download them as popular format 
            documents or even print them. They will be able to Edit them if necessary or even delete them. Also they will be able to set 
            reminders related to the Invoices and Quotations. They will be able to set tax/vat rate, service charge, shipment cost and 
            discount rate too. 

            There will be different types/levels of users with different type/levels of access. The Authorised users will be able to 
            Add/Create, List/Save, Edit or Delete invoice/quotation templates, System Users, Customers, Generate reports, sending mails. 
            Users will need to be Logged in to perform these tasks. Though managing templates, System settings, Company Information, 
            Managing User, Products or Customers will need Admin privilege. But other registered users will be able to perform rest of 
            the tasks. Customers will be able to view invoices/quotations related to them only.
     
        ## Risk Factors 
            **Not All risk factors have not been discovered yet.
                a. Some of the people designing the software are inexperienced
                b. How can we prevent lost orders on system failure?
                c. The system has to be easy for non-technical people to use.
                d. How do we handle many simultaneous users if needed?
                e. How do we handle the database crashing?

        ## System Level Use Case Diagram:
            **Actors:**
                a. System Admin
                b. System Operator/Registered Stuff
                c. Customer

            **Use Cases List:**
                01) Invoice Management
                02) Quotation Management
                03) Invoice/Quotation Templates Management
                04) Reports Management
                05) Products Management
                06) Customer Management
                07) System User Management
                08) Login

        ## Architecture Diagram
            <Include a description of the interfaces as well. These could be on
            the diagram, or listed in text.>

        ## ### Subsystem Descriptions
            <Include a brief description of each subsystem.>


# Use Case:

 01) a. Title: "**Invoice Management**"
        Primary Actor: Authorised User
        Goal in Context: Creating, Editing, Deleting, Sending a new Bill or Invoice
        Scope: Invoice
        Level: Stuff
        Stakeholders and Interests:
        Precondition: User is Logged in, products are entered
        Minimal Guarantees:
        Success Guarantees:
        Trigger: 
        Main Success Scenario:
        Extensions: