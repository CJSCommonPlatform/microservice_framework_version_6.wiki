As of version 1.5, the Framework now allows Multipart endpoints for file upload to be generated using RAML in a similar way to the other endpoint generation.

## The Raml

    /cases/{caseId}/casedocuments:
    post:
      description: |
        Upload Case Documents
        ...
        (mapping):
          requestType: multipart/form-data
          name: staging.command.upload-case-documents
        ...
      body:

        multipart/form-data:
          formParameters:
            file:
              description: The id of the newly stored case document
              type: file
      responses:
        202:
          description: Request accepted
        400:
          description: Bad Request
        500:
          description: Internal Server Error