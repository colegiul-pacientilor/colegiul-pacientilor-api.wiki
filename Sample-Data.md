## Create registry: POST http://localhost:3001/registries

{
    "name": "reg test 1",
    "description": "some description",
    "fields": [
        {
            "label": "Name",
            "description": "Patient full name",
            "reg_type": "1",
            "mandatory": "true",
            "type": "type"
        },
        {
            "label": "CPN",
            "description": "Patient CNP",
            "reg_type": "1",
            "mandatory": "true",
            "type": "type"
        },
        {
            "label": "Gender",
            "description": "Patient gender: male/female",
            "reg_type": "1",
            "mandatory": "true",
            "type": "type"
        },
        {
            "label": "Address",
            "description": "Patient gender: male/female",
            "reg_type": "1",
            "mandatory": "true",
            "type": "type"
        }
    ]
}

## Read registry: GET http://localhost:3001/registries/5942dc67aff0a7296843882f