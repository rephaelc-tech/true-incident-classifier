# Salesforce clienteling support tickets - data dictionary

Synthetic dataset of 10,000 support tickets from a Salesforce clienteling platform used by luxury retail stores. Each ticket is labelled as a real application incident or a false incident (a question caused by the user not knowing how the application works).

All data is fictitious. No real company, client or user data is included.

## Overview

| Item | Value |
|---|---|
| File | `salesforce_support_tickets.csv` |
| Rows | 10,000 tickets (about 1,000 per month) |
| Columns | 22 (1 identifier, 20 features, 1 target) |
| Period | 2026-01-01 to 2026-10-31 |
| Target | `classification`: `real_incident` (about 30%) / `false_incident` (about 70%) |

## Columns

All features are known at the moment the ticket is created, so the model can use them to classify a new ticket.

| Column | Type | Values / example | Description |
|---|---|---|---|
| `ticket_id` | string | INC-000001 | Unique identifier. Not a feature: do not use it for training. |
| `created_at` | datetime | 2026-03-14 10:32 | Ticket creation date and time (store local time). Derive hour and weekday from it. |
| `days_since_release` | integer | 3 | Days since the last application release (Salesforce seasonal release or internal version). |
| `channel` | category | portal, email, phone, chat | How the ticket was submitted. |
| `region` | category | Europe, Asia Pacific, Americas, Middle East | Region of the store. |
| `store_type` | category | flagship, boutique, department_store_corner | Type of store. |
| `user_role` | category | sales_advisor, store_manager, back_office, hq | Role of the person who opened the ticket. |
| `app_tenure_months` | integer | 18 | Months since the user started using the application. Missing for about 2% of tickets. |
| `training_completed` | category | yes, no | Whether the user completed the application training. |
| `tickets_last_90d` | integer | 2 | Number of tickets the user opened in the previous 90 days. |
| `device` | category | iPhone, iPad, desktop | Device used. |
| `app_version` | category | 4.12, 5.0, web | Mobile app version (`web` for desktop). A version older than the latest one means the user has not updated. Missing for about 3% of tickets. |
| `module` | category | client_profile, purchase_history, appointments, client_messaging, campaigns, login_sso, remote_selling | Functional area of the application concerned. |
| `description` | text | "Client profile stays blank after loading." | Free text written by the user. Missing for about 1% of tickets. |
| `error_message` | category | yes, no | Whether the user reported an error message. |
| `screenshot_attached` | category | yes, no | Whether a screenshot was attached. Missing for about 2% of tickets. |
| `reproducible` | category | yes, no, unknown | Whether the user can reproduce the problem. |
| `declared_priority` | category | P1, P2, P3, P4 | Priority chosen by the user (P1 = most urgent). Users tend to overestimate it. |
| `declared_impact` | category | just_me, my_store, multiple_stores | Scope of the problem as declared by the user. |
| `similar_tickets_24h` | integer | 12 | Number of similar tickets on the same module in the previous 24 hours. |
| `error_logs_module_24h` | integer | 340 | Number of errors logged by the system on the module in the previous 24 hours. Missing for about 4% of tickets (monitoring gaps). |
| `classification` | category | real_incident, false_incident | Target: label given by the support analysts after handling the ticket. |

## Columns intentionally left out

Resolution time, ticket status, solution applied and assigned analyst are not included. They are only known after the ticket has been handled, so using them would cause data leakage: the model would look excellent in training but could not work on new tickets.

## Built-in realism

- Noise: some descriptions are generic ("Not working, please help") and some users describe a real bug like a question, or the other way round.
- Label errors: about 4% of labels are wrong, as happens with manual classification.
- Missing values in five columns, listed above.

## Data drift from September 2026

On 2026-09-01, version 5.0 is released. From that date:

- a new module, `remote_selling` (video calls, payment links, shared looks), appears in about 20% of tickets, with vocabulary never seen before;
- monitoring is not yet configured for this module, so `error_logs_module_24h` is always 0 for it;
- ticket volume rises by about 15%.

Suggested use: train on January to August, then evaluate separately on September and October to observe the drift.

## Reference baseline

A simple logistic regression (one-hot encoding, TF-IDF on `description`), trained on January to August:

| Evaluation set | Accuracy | Recall on real incidents |
|---|---|---|
| Held-out January to August tickets | about 88% | about 70% |
| September to October tickets | about 83% | about 61% |
| September to October, `remote_selling` only | about 65% | about 31% |

Predicting `false_incident` for every ticket gives about 71% accuracy, so accuracy alone is misleading: recall on real incidents is the metric that matters most.
