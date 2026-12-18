# Product Catalog Microservice: TDD / BDD Final Project

A Python Flask REST API for managing a product catalogue, built with
test-driven development (unit tests first, then code) and verified with
behaviour-driven development (plain-English scenarios run through the
real web page with Behave and Selenium).

## Results

| Check | Result |
|---|---|
| Unit tests (`nosetests`) | 28 passing |
| Code coverage | 97% (required: 95%) |
| Linting (`make lint`) | 0 errors, pylint 10.00/10 |
| BDD scenarios (`behave`) | 9 scenarios, 111 steps passing |
| Grade | 34/34 (100%) |

## What was built

- **REST API:** create, read, update, delete and list products, with
  search by name, category and availability
- **Unit tests:** for the Product model and every API endpoint,
  including not-found and invalid-data cases
- **BDD scenarios:** read, update, delete, list all, and search by
  name, category and availability, tested through the admin web page

## How to run

```bash
bash ./bin/setup.sh      # then open a new terminal
nosetests                # unit tests and coverage
make lint                # code quality checks
honcho start             # start the service (terminal 1)
behave                   # run BDD scenarios (terminal 2)
```

## Project report

See `TDD_BDD_Final_Project_Report.docx` for the full write-up: requirements,
evidence screenshots, issues encountered and how they were resolved.

---
