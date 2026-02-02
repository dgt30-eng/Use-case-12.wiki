These endpoints return information about the types of data that can make up the event.

#### Beacon Types

- Method: GET

- URL: {baseUrl}/masterTables/v1/**beaconTypes**

- Returns list of elements (id, name)
  
  ```json
  [
      {
          "id": 1,
          "name": "Start"
      },
      {
          "id": 2,
          "name": "Intermediate"
      },
      {
          "id": 3,
          "name": "End"
      },
      {
          "id": 4,
          "name": "Unique"
      }
  ]
  ```

#### Device Types

- Method: GET

- URL: {baseUrl}/masterTables/v1/**deviceTypes**

- Returns list of elements (id, name)
  
  ```json
  [
      {
          "id": 1,
          "name": "Cono"
      }
  ]
  ```

#### Device Use Types

- Method: GET

- URL: {baseUrl}/masterTables/v1/**deviceUseTypes**

- Returns list of elements (id, name)
  
  ```json
  [
      {
          "id": 3,
          "name": "Infrastructure"
      }
  ]
  ```

#### Event Types

- Method: GET

- URL: {baseUrl}/masterTables/v1/**eventTypes**

- Returns list of elements (id, name)
  
  ```json
  [
      {
          "id": 1,
          "name": "Encendido"
      },
      {
          "id": 2,
          "name": "Activado"
      },
      {
          "id": 3,
          "name": "Apagado"
      }
  ]
  ```

#### 