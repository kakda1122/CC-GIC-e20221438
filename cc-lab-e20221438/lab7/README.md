# Cloud Lab 7 Submission — API Gateway and DynamoDB

- **Student name:** Chheang Kakda
- **Student ID:** e20221438
- **Learner Lab user name:** voclabs/user5812443=CHHEANG_KAKADA_2
- **Date completed:** 2026-12-20

---

## 1. DynamoDB table

![Fruits table](images/01-dynamodb-table.png)

The `Fruits` table with partition key `Name (String)`, sort key `Color (String)` and table status **Active**.

## 2. Table items

![Items in the Fruits table](images/02-dynamodb-items.png)

**Explore table items** after running `populate_table.py`: the three items `Apple / Green / Sour`, `Apple / Red / Sweet` and `Lemon / Yellow / Sour`.

## 3. REST API resources

![API resources and methods](images/03-api-resources.png)

`FruitsAPI` with the resource `/fruit` and its **POST** method, and the child resource `/fruit/{name}` with its **GET** method.

## 4. GET mapping template

![GET mapping template](images/04-get-mapping-template.png)

The GET method's **Integration request**: AWS service **DynamoDB**, action `GetItem`, the path parameter `name` mapped from `method.request.path.name`, the query string `color` mapped from `method.request.querystring.color`, and the `application/json` mapping template.

## 5. POST /fruit

![POST request](images/05-post-request.png)

`python3 add_fruit.py` sends the payload `{'name': 'Grapes', 'color': 'Green', 'flavor': 'Sour'}`. `PutItem` answers `{}` when it succeeds, and the following `GET /fruit/Grapes?color=Green` returns the new item.

## 6. GET /fruit/{name}

![GET request](images/06-get-request.png)

`python3 get_fruit.py` calls `GET /fruit/Apple?color=Red` and receives the item as DynamoDB stores it: `Name` Apple, `Color` Red, `Flavor` Sweet.

## 7. Stage and Invoke URL

![Stage v1](images/07-stage.png)

Stage `v1` with the Invoke URL `https://amyxqti71f.execute-api.us-east-1.amazonaws.com/v1`.

## Scripts

- [populate_table.py](populate_table.py)
- [get_fruit.py](get_fruit.py)
- [add_fruit.py](add_fruit.py)

---

## Questions

1. `Apple / Red` and `Apple / Green` are two separate items. Why does DynamoDB accept two items with the same `Name`?

   The table has a **composite primary key**: the partition key `Name` plus the sort key `Color`. An item is identified by both values together, so only the pair must be unique. `Apple / Red` and `Apple / Green` share the partition key, so DynamoDB stores them in the same partition, sorted by `Color`, but they are two different keys. A second `put_item` with `Apple / Red` would overwrite the first item instead of creating a new one.

2. Your API's `GET` method sends a `POST` request to DynamoDB. Explain why.

   The client-facing method (`GET`) and the integration's HTTP method are separate settings. DynamoDB's API is not a REST API with one URL per item: every action (`GetItem`, `PutItem`, `Query`, …) is an HTTP **POST** to the DynamoDB endpoint, with the action name and a JSON body describing the request. So API Gateway must call DynamoDB with `POST` and the action `GetItem`, even though the client only reads data with `GET`.

3. What does a mapping template do? Use your GET template as the example: where does each value come from?

   A mapping template (written in Velocity Template Language) converts the client's request into the payload the backend expects. My GET template builds the JSON that `GetItem` needs:
   - `"TableName": "Fruits"` is a fixed value written in the template.
   - `"Name": {"S": "$input.params('name')"}` comes from the **path parameter** `{name}`, for example `Apple` in `/fruit/Apple`.
   - `"Color": {"S": "$input.params('color')"}` comes from the **query string parameter** `color`, for example `Red` in `?color=Red`.

   So the request `GET /fruit/Apple?color=Red` becomes `{"TableName": "Fruits", "Key": {"Name": {"S": "Apple"}, "Color": {"S": "Red"}}}`.

4. What happened when you called `GET /fruit/Apple` **without** the `color` parameter? Why?

   I called `https://amyxqti71f.execute-api.us-east-1.amazonaws.com/v1/fruit/Apple` with `curl`. The API answered **HTTP 200**, but the body was an error from DynamoDB:

   ```json
   {"__type":"com.amazon.coral.validate#ValidationException","message":"One or more parameter values are not valid. The AttributeValue for a key attribute cannot contain an empty string value. Key: Color"}
   ```

   `color` is marked **Required**, but the method has no request validator (**Request validator: None** in the method request settings), so API Gateway does not reject the request. `$input.params('color')` returns an empty string, the template sends `"Color": {"S": ""}`, and DynamoDB refuses an empty value for a key attribute. `GetItem` needs the full primary key, partition key and sort key. The status is still 200 because the integration response only has the default mapping, which passes DynamoDB's answer through with status 200. A request validator, or an integration response that maps `400` errors, would return a proper 400.

5. This API has no server and no Lambda function. Name one advantage and one limit of integrating API Gateway directly with DynamoDB.

   - **Advantage:** there is no code to write, deploy or patch and no Lambda to pay for. The request goes straight from API Gateway to DynamoDB, so there is one less hop (lower latency, no cold start) and fewer parts that can fail.
   - **Limit:** all logic must fit in mapping templates. There is no real validation or business logic, and the client sees DynamoDB's raw format (`{"S": "Apple"}`) and raw errors, as in question 4. The API is also tied directly to the table's schema, so changing the table means changing the templates.

## Problems and how I solved them (optional)

- **`POST /fruit` returned `{}`.** This looked like an empty or failed answer, but `PutItem` returns an empty object when it succeeds. The `GET /fruit/Grapes?color=Green` in the same script confirmed that the item was saved (screenshot 5).

## AI note (optional)

One suggestion an AI tool gave you and how you checked it.

## Clean up

- [x] `FruitsAPI` deleted.
- [x] `Fruits` table deleted.
