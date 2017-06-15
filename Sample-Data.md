## Create registry: POST http://localhost:3001/registries

```{```
    ```"name": "reg test 1",```
    ```"description": "some description",```
    ```"fields": [```
        ```{```
            ```"label": "Name",```
            ```"description": "Patient full name",```
            ```"reg_type": "1",```
            ```"mandatory": "true",```
            ```"type": "type"```
        ```},```
        ```{```
            ```"label": "CPN",```
            ```"description": "Patient CNP",```
            ```"reg_type": "1",```
            ```"mandatory": "true",```
            ```"type": "type"```
        ```},```
        ```{```
            ```"label": "Gender",```
            ```"description": "Patient gender: male/female",```
            ```"reg_type": "1",```
            ```"mandatory": "true",```
            ```"type": "type"```
        ```},```
        ```{```
            ```"label": "Address",```
            ```"description": "Patient gender: male/female",```
            ```"reg_type": "1",```
            ```"mandatory": "true",```
            ```"type": "type"```
        ```}```
    ```]```
```}```

## Add case: http://localhost:3001/registries/5942dc67aff0a7296843882f/records 
{
        "name": "record1",
         "values": [
            {
                "name": "Name",
                "value": "Ionut Pistol",
                "field_type": "type"
            },
            {
                "name": "CNP",
                "value": "191212321321",
                "field_type": "type"
            },
            {
                "name": "Gender",
                "value": "Male",
                "field_type": "type"
            },
            {
                "name": "Address",
                "value": "Dimitrie Pompeiu 6A",
                "field_type": "type"
            }
         ]
}

## Read registry: GET http://localhost:3001/registries/5942dc67aff0a7296843882f