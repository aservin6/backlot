# API Conventions

## Base path

/api/v1

## JSON response shape

Successful single-resource response:

{
  "data": {}
}

List response:

{
  "data": [],
  "pagination": {
    "limit": 25,
    "cursor": "..."
  }
}

Error response:

{
  "error": {
    "code": "validation_error",
    "message": "Invalid request",
    "details": {}
  }
}
