# Project Design Phase

## Architecture
Salesforce CRM-based architecture

## Objects Used
- Member
- Class
- Booking

## Relationships
- Member → Booking (1:M)
- Class → Booking (1:M)

## Key Fields
Member:
- Full Name
- Membership Status
- Subscription Dates

Class:
- Class Name
- Trainer
- Schedule
- Capacity

Booking:
- Member
- Class
- Booking Date

## Validation Rules
- Booking allowed only if payment is completed
