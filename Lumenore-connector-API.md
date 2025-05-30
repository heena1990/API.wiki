# Lumenore Connector API Documentation

The Lumenore Connector API allows you to programmatically integrate external data sources into Lumenore for analytics, dashboarding, and visualization.

## Authentication
All API requests must include a valid bearer token in the Authorization header.

**Authorization**: Bearer <your_access_token>

To get your access token, use the [Lumenore Auth API] or log in to the Developer Console.

## Endpoints:
### Create a New Connector 
#### Description: 
Creates a new data connector in Lumenore.

`POST /api/v1/connectors`

#### Request Headers:
Content-Type: application/json  
`Authorization`: Bearer <token>

#### Request Body:
`{`
  `"connector_name": "MySQL Connector",`

  `"connector_type": "mysql",`

  `"host": "db.example.com",`

  `"port": 3306,`

  `"database": "sales_db",`

  `"username": "db_user",`

  `"password": "secure_password"`
`}`

#### Response
`Request Body:
`{`
  `"connector_name": "MySQL Connector",`

  `"connector_type": "mysql",`

  `"host": "db.example.com",`

 ` "port": 3306,`

 ` "database": "sales_db",`

 ` "username": "db_user",`

 ` "password": "secure_password"`
`}`

***

### Test Connector
#### Description

Tests the validity of the connector credentials and connection.

`POST /api/v1/connectors/test`

#### Request
`{
  "connector_id": "connector_12345"
}
`
#### Response
`{
  "status": "success",
  "message": "Connection successful"
}
`

***

### Fetch Data from Connector
#### Description:
Query and fetch data from a connected source.

`POST /api/v1/connectors/query`

#### Request:
`{`
  `"connector_id": "connector_12345",`
  `"query": "SELECT * FROM orders WHERE order_date >= '2024-01-01'"`
`}`

#### Response:
`{`
  `"status": "success",`
  `"data": [`
    `{`
      `"order_id": "101",`
      `"customer": "John Doe",`
      `"order_date": "2024-01-02",`
      `"amount": 120.00`
    `},`
    `...`
  `]`
`}`

***

### Delete Connector

#### Description:

Deletes the connector and removes it from Lumenore.

`DELETE /api/v1/connectors/{connector_id}`

#### Response:

`{`
  `"status": "success",`
  `"message": "Connector deleted successfully"`
`}`

### Supported Connector Types
* mysql
* postgresql
* google_sheets
* salesforce
* csv_upload
* mongodb
* rest_api

### Notes
* Always use secure, encrypted channels when passing credentials.
* Use the test endpoint before saving a connector to ensure connectivity.
* Avoid sharing your access token; treat it like a password.
