# WhatNext Vision Motors (Salesforce CRM)

A Salesforce CRM application built to manage vehicles, dealers, customers, orders, test drives, and service requests.

## Key Features
- **Custom Objects:** `Vehicle__c`, `Vehicle_Dealer__c`, `Vehicle_Customer__c`, `Vehicle_Order__c`, `Vehicle_Test_Drive__c`, `Vehicle_Service_Request__c`
- **Lightning App:** WhatNext Vision Motors (with custom tabs, Reports & Dashboards)
- **Flows:**
  - `Auto_Assign_Dealer` – Auto-assigns the nearest dealer on order creation
  - `Test_Drive_Reminder` – Sends a reminder email 1 day before a scheduled test drive
- **Apex & Automation:**
  - `VehicleOrderTriggerHandler.cls` – Prevents out-of-stock orders & updates stock on confirmation
  - `VehicleOrderTrigger.trigger` – Trigger on `Vehicle_Order__c`
  - `VehicleOrderBatch.cls` – Batch job to confirm pending orders when stock is available
  - `VehicleOrderBatchScheduler.cls` – Daily scheduler for the batch job (12:00 PM)
