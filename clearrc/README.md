# ClearRC — Campus to Cloud Hackathon (Techfest, IIT Bombay) Round 1

**Live prototype:** https://aryan787913.github.io/portfolio/clearrc/index.html  
**Code:** https://github.com/Aryan787913/portfolio/tree/main/clearrc  
**Demo video (under 3 min):** https://drive.google.com/file/d/1Tf1bnb7SYksUlqVzS4K23AGN-9Lr9C0N/view?usp=drivesdk

## Idea brief
ClearRC gets a sold vehicle out of the seller's name.

**Problem:** In India, when someone sells a used car or bike, the RC often stays in the seller's name if the transfer is never completed. Challans, fines and accident liability then reach the seller.

**Solution:** The seller enters the vehicle number, sale date and buyer name. ClearRC shows a countdown to the RTO deadline and a step-by-step transfer checklist (Form 29, Form 30, documents, Parivahan check) that the seller ticks off until their name is clear.

## Why ClearRC stands out
Spinny, Cars24 and CarWale protect sellers only when the vehicle is sold through them, and agents like DriveX charge per transfer. ClearRC is free for private sales (OLX, Facebook, friends, family), covers bikes and cars, needs no login, and gives the seller a printable Seller Protection Delivery Note recording the date and time of handover, plus deadline, WhatsApp and calendar reminders.

## Build summary
Current prototype: mobile-friendly web app (`index.html`). Features: multiple sold vehicles saved on the device, 14-day deadline countdown, 6-step transfer checklist with progress bar, WhatsApp reminder to the buyer, calendar (.ics) deadline reminder 3 days before, direct link to Parivahan. AWS deployment is in progress.

Planned AWS stack (Free Tier):
- **AWS Amplify Hosting** – live web app over HTTPS
- **Amazon DynamoDB** – saved transfer plans
- **AWS Lambda + Amazon SES** – deadline reminder emails

Why AWS: free tier, serverless (no server to manage), scales without changes.
