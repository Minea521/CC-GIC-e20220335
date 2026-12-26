# Cloud Lab 7 Submission — API Gateway and DynamoDB

- **Student name:** Chea Chanminea
- **Student ID:** e20220335
- **Learner Lab user name:**  voclabs/user5619252=CHEA_CHANMINEA
- **Date completed:** 17/12/2026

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

    Answer: DynamoDB accepts both items because `Name` alone is not the full primary key. The table uses `Name` as the partition key and `Color` as the sort key, so `Apple / Red` and `Apple / Green` are unique key combinations. 

2. Your API's `GET` method sends a `POST` request to DynamoDB. Explain why.

    Answer: The API Gateway integration uses the DynamoDB API internally through HTTP `POST`. DynamoDB actions such as `GetItem` are not normal REST methods; API Gateway sends a signed `POST` to DynamoDB and places the requested action and parameters in the request body.

3. What does a mapping template do? Use your GET template as the example: where does each value come from?

    Answer: A mapping template converts the incoming API request into the format DynamoDB expects. In the GET template:

    - `TableName` is the fixed table name, `Fruits`.
    - `Name` comes from the `{name}` path parameter.
    - `Color` comes from the `color` query parameter.
    - The completed JSON then becomes a DynamoDB `GetItem` request.

4. What happened when you called `GET /fruit/Apple` **without** the `color` parameter? Why?

    Answer: Calling `GET /fruit/Apple` without `color` failed or could not identify an item because `Color` is part of the table’s primary key. DynamoDB needs both `Name` and `Color` to retrieve an exact item, while `Name `alone does not identify which Apple record is wanted.

5. This API has no server and no Lambda function. Name one advantage and one limit of integrating API Gateway directly with DynamoDB.

    Answer: 
    
    The advantage is that it removes the need to write and maintain a Lambda function, reducing code and infrastructure.

    The limitation is direct integration becomes difficult for complex validation, calculations, error handling, or custom business logic. Those cases usually require Lambda or another application layer.

## Problems and how I solved them (optional)

## AI note (optional)

One suggestion an AI tool gave you and how you checked it.

## Clean up

- [done] `FruitsAPI` deleted.
- [done] `Fruits` table deleted.
