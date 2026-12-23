# Agathamudi Mahesh

I’m a 2025 Computer Science graduate looking for an entry-level Python or software developer role. I build APIs and web applications, and I’m learning how to integrate LLMs into them.

[Portfolio](https://mahesh-portfolio-beta-seven.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/maheshagathamudi/)

## Selected projects

### [Support ticket management](https://github.com/Maheshagathamudi/smart-support-ticket-management-system)

Customers can open tickets and add comments. Agents work on assigned tickets, and administrators manage assignments. A Celery task checks overdue high-priority and critical tickets and checks for a previous breach before adding an alert.

[API tests for ticket creation, comments and login](https://github.com/Maheshagathamudi/smart-support-ticket-management-system/blob/main/tests/test_api.py) · [Overdue ticket checks](https://github.com/Maheshagathamudi/smart-support-ticket-management-system/blob/main/app/tasks/sla.py)

### [Fraud detection engine](https://github.com/Maheshagathamudi/fraud-detection-project)

The FastAPI service checks transaction amounts and counts recent requests over a ten-minute window. If a client retries the same request with the same key, the API returns the stored decision. Reusing the key with different data raises a conflict.

The optional ML workflow uses synthetic transactions. It selects a classification threshold on a validation set and reports precision and recall on a separate test set.

[Transaction logic](https://github.com/Maheshagathamudi/fraud-detection-project/blob/main/backend/app/services/transactions.py) · [Risk rules](https://github.com/Maheshagathamudi/fraud-detection-project/blob/main/backend/app/rules/engine.py) · [Model evaluation](https://github.com/Maheshagathamudi/fraud-detection-project/blob/main/ml-engine/training/train.py)

### [ExpenseIQ](https://github.com/Maheshagathamudi/ExpenseIQ)

A React, Express and MongoDB dashboard for tracking income, expenses and budgets. The CSV importer reads transaction descriptions and assigns spending categories.

[CSV import](https://github.com/Maheshagathamudi/ExpenseIQ/blob/main/server/routes/importRoutes.js) · [Dashboard calculations](https://github.com/Maheshagathamudi/ExpenseIQ/blob/main/server/controllers/dashboardController.js)
