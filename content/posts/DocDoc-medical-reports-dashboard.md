s
+++
title = 'DocDoc - A Private Medical Documents Organiser and Visualizer'
date = 2023-09-24T02:27:36+05:30
draft = true
+++

DocDoc started as a simple medical documents organiser for my father's evergrowing medical documents - prescriptions, reports, bills, et al.  
The primary feature of the application initially was to be able to store these documents and metadata in a way that it can be easily retrieved - by tagging & color-coding the tags.  

The current repo does that but it's quite rudimentary.  

By natural extension, the data being stored is to be visualised, primarily the reports to see progression and correlation.  
The bills and prescriptions can be sorted and organised, acting as an auxiliary to each other and the corresponding reports.  
The datastore can be may queryable in natural language to pull from pathalogy reports as well as imaging diagnostics, while the pathalogy reports are to be visualised as per progression with timeline on the abscissa and the specific marker on the ordinate, while carefully maintaining unit and reference range consistency across multiple reports, making it uniform wherever necessary, basing the SI-unit or the most appropriately used unit for the particular marker. 

The application is designed to be a local application with the option of being run locally or the datastore may be synced to an external location, be it NAS or cloud, with end to end encryption. Since it will be working with sensitive and private medical data, data minimization and PII-data anonymization must be built-in and considered at the earliest stages possible. There are to be specific views for patients, doctors & medical professionals, admin & insurance providers, with granular controls over what data is to be shared with whom, including features like auto-redaction, temporary access credentials, etc.  

This vision is for the application to be made using FOSS libraries and toolchains, with the codebase being open source, however, there may be certain parts that are not open source, such as the data itself or the compiled application, depending on the needs of the users. The final application can be packaged as a free product for patients made accessible through healthcare providers like the hospitals or clinics themselves.

The value add must be for both the patients and the doctors and medical professionals, who will be the primary customers when the applcation reaches a production-ready market-ready state. Doctors should be able to gain from the enhanced context of the patients' medical history, while the patients gain from the improved ease of access to their medical reports and the ability to share them with their doctors and medical professionals. The admins and insurance providers gain from the reduced overhead in terms of data storage and retrieval, as well as the ability to provide their services more efficiently and effectively.  
Doctors can use DocDoc as their diagnostic companion, aiding in faster diagnosis timelines, reduced cognitive load during diagnosis and treatment planning, and a more personalized approach to patient care. The agentic nature of the application is to make it as interactive and intuitive to use as possible for the doctors, with minimal learning curve and maximum efficiency. For other users, it is to reduce menial tasks and maximise output.  
Doctors can make it their own through customising the application to such an extent that it becomes an extension of their own clinical practice.
Faster research and development - doctors can make use of the data (anonymised and with user consent) to further research and development in their respective fields, by identifying trends and patterns in the data that may not be apparent otherwise.  
In their day-to-day diagnois, it can help explore rare and overlooked diagnoses and share the relevant research work and literature at each step for doctors to accurately and reliably make their own decisions. 
