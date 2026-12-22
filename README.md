# API testing with Postman

![Postman](https://img.shields.io/badge/Postman-0D1117?style=flat-square&logo=postman&logoColor=00E5FF) ![newman](https://img.shields.io/badge/newman-0D1117?style=flat-square) ![REST](https://img.shields.io/badge/REST_API-0D1117?style=flat-square) ![assertions](https://img.shields.io/badge/assertions-29-0D1117?style=flat-square) ![failures](https://img.shields.io/badge/failures-0-0D1117?style=flat-square)

A Postman collection with real assertions against [JSONPlaceholder](https://jsonplaceholder.typicode.com), run by newman in GitHub Actions. Twelve requests, 29 assertions, all passing.

## What it covers

| Area | Requests | What is asserted |
| --- | --- | --- |
| Posts | List, single, create, update, delete | Status codes, the full 100-record collection, field contract on every record, echo of sent values, assigned ids, response time under two seconds |
| Users | List, single, missing | Record count, email format, nested address and company objects, 404 for a missing user |
| Comments | Filter by post, unknown parameter | Filtering returns only the matching records, an unknown parameter is ignored rather than erroring |
| Failure cases | Missing post, missing user, empty create body | 404 with an empty body for missing resources; the API accepts a create with no fields, which the collection asserts explicitly so the behaviour is documented rather than assumed |

The last row is the interesting one. A test suite that only checks the happy path tells you nothing about the contract, so the collection pins down what this API actually does at the edges: it returns 404 with `{}` rather than an error object, and it does not validate required fields on create.

## Run it

```bash
npm install -g newman
newman run collection.json -e environment.json
```

Against another environment, copy `environment.json`, change `baseUrl`, and pass the new file.

## CI

`.github/workflows/api-tests.yml` installs newman and runs the collection on every push and pull request. A failing assertion fails the build.

## Verified locally before the first push

Full run: 12 requests, 29 assertions, 0 failures, average response time 75ms.
