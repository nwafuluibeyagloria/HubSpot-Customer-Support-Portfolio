# HubSpot-Customer-Support-Portfolio
A working HubSpot support environment for a fictional B2B SaaS company (NexaFlow). I set up ticketing, automation, SLAs, reply templates, macros, a knowledge base, a CSAT survey and a reporting dashboard, then documented what was built and what I would add next.

---
**Demo video** 
[Watch the 4-minute walkthrough](https://www.loom.com/share/62c2c226b93d44d1a1d8158abdd5bcb6) 


## How this was built
 
I configured everything below in a real HubSpot account, using a 14-day Professional trial for features beyond the free tier. Customer data is fictional. Nothing here is client work and no performance figures are claimed, and the screenshots show how the system behaves.


## What's inside

|Area                                                           |Status                    |Folder                   |
|:------------------------------------------------:             |:--------------------:    |:---------------------:  |
|Contacts and companies                                         |✅ Built live            |crm-setup                 |
|Ticket pipeline and custom ticket properties                   |✅ Built live            |ticketing                 |
|13 test tickets across realistic scenarios                     |✅ Built live            |ticketing                 |
|5 automation workflows                                         |✅ Built live            |workflows                 |
|SLA goals by ticket priority                                   |✅ Built live            |SLA                       |  
|5 reply templates                                              |✅ Built live            |templates                 |  
|3 macros (Resolve and close, Escalate to L2 and log as bug)    |✅ Built live            |macros                    |    
|Knowledge base (3 published articles)                          |✅ Built live            |knowledge-base            |  
|CSAT survey, sent automatically on ticket close                |✅ Built live            |feedback                  |  
|Support dashboard (4 reports)                                  |✅ Built live            |reporting                 | 
|Playbooks, live chat flows                                     |✅ Built live            |playbook                  |
|NPS survey and feedback recovery process                       |Designed                  |feedback                  |       
|Standard operating procedures                                  |Designed                  |sops                      |
---

### Ticketing ✅ Built live

A dedicated NexaFlow Support pipeline with stages for new requests, in progress, awaiting customer response, escalated and closed. The custom ticket property Customer Tier (Starter, Growth, Enterprise, VIP) supports priority handling.

Thirteen tickets cover billing questions, login problems, bugs, cancellation requests, a VIP outage and general how-to questions. Ticket names are deliberately written so some trigger automations and others do not, showing both paths.

### Ticket board pipeline NexaFlow 

![](TicketBoardPipelineNexaFlow.png)    

---
### Workflows ✅ Built live

|ID	   |Name                  |Trigger                                          |Whhat it does                       |
|:--   |:------------------:  |:---------------------------------:              |:---------------------------------- |
|WF-01 |Route Billing Tickets |Ticket name contains billing, invoice or payment |Sets Priority to High, assigns an owner, creates a follow-up task, notifies the owner|
|WF-02	|VIP Fast-Track	       |Customer Tier is VIP	                            |Sets Priority to High, assigns an owner, creates a 30-minute response task, notifies the owner|
|WF-03	|Route Bug Reports	    |Ticket name contains bug, error, broken or crash	|Sets Priority to High, assigns an owner, creates a reproduce-and-log task, notifies the owner|
|WF-04	|Cancellation Risk	    |Ticket name contains cancel or cancellation	     |Sets Priority to High, assigns an owner, creates a customer-contact task, notifies the owner|
|WF-05	|Post-Resolution CSAT	 |Ticket status is Closed                          |	Sends the CSAT survey to the ticket's contact|

Evidence that the automation did the work: HubSpot's property history for a VIP ticket shows the Workflow changed its Priority to WF-02 VIP Fast-Track, with a timestamp.

![](TicketWorkflow.png)


Triggers use ticket name keywords for billing, bugs and cancellations because they are always present on the create form. Customer Tier is set after creation, so WF-02 triggers when it changes.
All five workflows enrol only new tickets so test data stays clean.

|Automation                                         |Workflow                                              |
|:------------------------------------------:       |:--------------------------------------------:        |
|![](Automationboard.png)                           |![](AutomationWorkflow.png)

---
### SLA & Pausing rule ✅ Built live

SLA goals keyed on ticket Priority, with the timer paused while the ticket is in Awaiting Customer Response.

|Priority	             |First reply	            |Next reply	                 |Time to close               |
|:------------------:  |:-----------------:     |:-----------------------:   |:------------------------:       
|Urgent                |	15 minutes	            |1 hour	                     |2 hours
|High	                 |30 minutes	             |2 hours	                    |4 hours
|Medium	               |4 hours	                |8 hours	                    |1 day
|Low	                  |8 hours	                |1 day	                      |2 days

Not done: timers run 24/7. A production setup would use business hours.

![](SLAs&Pausingrule.png)

### Templates and macros ✅ Built live

#### Templates 
Acknowledgement, Login help, Billing query, Bug received, Resolved. Each uses the contact's first name as a personalisation token.

![](MessageTemplete.png)

![](MessageTemplatePreview.png)

#### Macros 

- Resolve and close: sends the Resolved template and sets the ticket to Closed. Closing also triggers the CSAT survey (WF-05), so one click completes the support cycle.
- Escalate to L2: sets Priority to Urgent, status to Escalated and sends a customer message explaining that a specialist is taking over.

![](MacrosRule.png)

![](MacrosTemplete.png)

---

### Knowledge base ✅ Built live

A NexaFlow Help Centre with three published articles written in plain language with step-by-step instructions.

- I can't log in to my account
- How does billing work, and where can I find my invoices?
- How do I report a bug so it gets fixed quickly?
