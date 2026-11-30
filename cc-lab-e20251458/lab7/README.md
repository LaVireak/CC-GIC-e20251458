# Cloud Lab 7 Submission — API Gateway and DynamoDB

- **Student name:** La Vireak
- **Student ID:** e20251458
- **Learner Lab user name:** LA_VIREAK
- **Date completed:** 2026-11-30

---

## 1. DynamoDB table

![Fruits table](images/01-dynamodb-table.png)

## 2. Table items

![Items in the Fruits table](images/02-dynamodb-items.png)

## 3. REST API resources

![API resources and methods](images/03-api-resources.png)

## 4. GET mapping template

![GET mapping template](images/04-get-mapping-template.png)

## 5. POST /fruit

![POST request](images/05-post-request.png)

## 6. GET /fruit/{name}

![GET request](images/06-get-request.png)

## 7. Stage and Invoke URL

![Stage v1](images/07-stage.png)

## Scripts

- [populate_table.py](populate_table.py)
- [get_fruit.py](get_fruit.py)
- [add_fruit.py](add_fruit.py)

---

## Questions

1. `Apple / Red` and `Apple / Green` are two separate items. Why does DynamoDB accept two items with the same `Name`?

   The primary key of `Fruits` is `Name` and `Color` together. `Name` is the partition key and `Color` is the sort key, so only the pair has to be unique. `Apple / Red` and `Apple / Green` share a partition key but have different sort keys.

2. Your API's `GET` method sends a `POST` request to DynamoDB. Explain why.

   DynamoDB's API takes its actions, including `GetItem`, as HTTP `POST` requests with a JSON body that says what to read. The caller still sends a `GET` to API Gateway, and API Gateway turns it into the `POST` that DynamoDB expects.

3. What does a mapping template do? Use your GET template as the example: where does each value come from?

   A mapping template converts the request API Gateway receives into the format the backend expects. In my GET template, `TableName` is fixed text, `Fruits`. The `Name` value is `$input.params('name')`, which comes from the `{name}` part of the path. The `Color` value is `$input.params('color')`, which comes from the `color` query string. For `/fruit/Apple?color=Red` that gives the key `Apple / Red`.

4. What happened when you called `GET /fruit/Apple` **without** the `color` parameter? Why?

   The call returned HTTP 200 with a DynamoDB `ValidationException`: "The AttributeValue for a key attribute cannot contain an empty string value. Key: Color". I had marked `color` as Required, but the method has no request validator, so API Gateway did not check it. The template filled `Color` with an empty string and DynamoDB rejected it.

5. This API has no server and no Lambda function. Name one advantage and one limit of integrating API Gateway directly with DynamoDB.

   One advantage is that there is no server or Lambda code to run, maintain or pay for, and one less hop for each request. One limit is that mapping templates can only reshape data. Business logic or real validation is hard to write there, and the response comes back in DynamoDB's own format, such as `{"S": "Red"}`.

## Problems and how I solved them (optional)

Marking `color` as Required did not stop calls that left it out (question 4). Turning on a request validator for query string parameters would fix this. I did not change it in this lab.

## AI note (optional)

An AI assistant called `GET /fruit/Apple` without `color` and explained that the missing request validator was the reason it was not blocked. I can see the same thing in the console: the GET method request shows "Request validator: None".

## Clean up

- [x] `FruitsAPI` deleted.
- [x] `Fruits` table deleted.
