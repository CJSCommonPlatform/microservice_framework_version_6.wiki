This section of the wiki contains information relevant to developers wishing to make use of the framework in their applications.

# Adapters

## REST adapter generator

The REST adapter generator is for use with the [RAML Maven Plugin](https://github.com/CJSCommonPlatform/raml-maven). It generates REST adapters for incoming REST requests, driven from RAML definitions of your service endpoints.

### Action mapping

The adapter generator needs a mechanism to map incoming requests to actions within the framework. A combination of the resource endpoint and a mediatype is used to determine the action. For POST requests, the mediatype of the request body can be used. For GET requests, the accepted mediatype of the response body can be used.

The RAML Maven Plugin currently only understands RAML 0.8 which does not support RAML annotations, etc. So to allow mappings to be defined within the RAML, the generator looks for custom blocks of YAML embedded within the `description` field of each resource.

The generator looks for a block within the description that is delimited with `...`. Each block can contain multiple `(mapping)` definitions, with the following fields:

* `requestType` - the mediatype of a POST body
* `responseType` - the mediatype of an accepted GET response body
* `name` - the name of the action that will handle the request

For example:

```
/users/{userId}:
  description: |
    Create user or Update user
  post:
    description: |
        ...
        (mapping):
            requestType: application/vnd.people.user+json
            name: people.create-user
        (mapping):
            requestType: application/vnd.people.modified-user+json
            name: people.update-user
        ...
    body:
        application/vnd.people.user+json:
            schema: !include json/schema/people.user.json
            example: !include json/create-user.json
        application/vnd.people.modified-user+json:
            schema: !include json/schema/people.modified-user.json
            example: !include json/update-user.json
  get:
    description: |
        ...
        (mapping):
            responseType: application/vnd.people.user+json
            name: people.get-user
        (mapping):
            responseType: application/vnd.people.user-summary+json
            name: people.get-user-summary
        ...
    responses:
        200:
            body:
                application/vnd.people.user+json:
                application/vnd.people.user-summary+json:
```

This behaviour is currently switched off by default. It can be enabled by adding the following to the `raml-maven-plugin` configuration:

```
<generatorProperties>
    <actionMapping>true</actionMapping>
</generatorProperties>
```
# Logging

Logging is implemented within the framework using the SLF4J API. The framework components provide a couple of types of logging that can be turned on for diagnostic purposes:

* _Message trace_ - this records the passage of a message through the framework components from entry point to exit point, using the message ID from the metadata of the message wherever possible to allow separate log lines to be related. Output is at `TRACE` level.
* _JSON schema validation errors_ - these are logged at `DEBUG` level when an incoming message fails to validate against the relevant JSON schema.

Framework logging can be controlled by changing the logging level of the `uk.gov.justice.services` category.
