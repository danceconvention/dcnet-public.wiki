# Regression Testing Levels
## P0: Event Signup Flow
### General
* Start page
* Feedback page
* Contacts page
* Language switcher

### User Part
* Anonymous signup
* Signup for existing user
* Signup from event/contest invitation
* Review payment methods
* Pay using PayPal sandbox

### Promoter part
* List/review signups
* Update signup status
* Set special prices
* Manage invoices
* Add/remove payments

### System Signup & Account Management
* Signup as competitor
* Signup as promoter
* Account activation
* Password reminders
* Personal account page

## P1: Event & registrations management 
### Event Management
* Add/create/update/delete pricing policies
* Add/create/update/delete passes
* Add/create/update/delete contests
* Add/create/update/delete options
* Manage staff

### Registrations Management
* Add administrative signups (permanent/temporary accounts)
* Manage existing signups
* Check competitors list
* Check payments/pricing policies lists

## P2: Contest management
### Contest Management & Runtime
* Add/create/update/delete judges
* Add/create/update/delete rounds
* Edit judge assignments
* Run sample JnJ contest through all rounds
* Run sample Strictly contest through all rounds
* Run sample ProAm contest through all rounds
* Edge cases: JnJ finals with non-equals number of leaders/followers, multi-dance finals.
* Check: head judge scores consideration on/off mode.
* Check: all printed PDF documents
* Check: relative placement correctness

# Regression Testing Policy
* **P0**: Mandatory. Must be performed on sandbox during all major system updates.
* **P1**: On-demand or before opening major events registration.
* **P2**: On-demand or before starting major events.
