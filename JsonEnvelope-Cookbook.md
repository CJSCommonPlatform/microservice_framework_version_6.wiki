### To create a full JsonEnvelope
        
    import static uk.gov.justice.services.messaging.DefaultJsonEnvelope.envelope;
    import static uk.gov.justice.services.messaging.JsonObjectMetadata.metadataWithRandomUUID;

        final UUID correlationId = randomUUID();
        final UUID sessionId = randomUUID();
        final UUID userId = randomUUID();
        final UUID streamId = randomUUID();
        final String commandName = "notification-added";

        final JsonEnvelope command = envelope()
                 .with(metadataWithRandomUUID(commandName)
                        .withClientCorrelationId(correlationId.toString())
                        .withSessionId(sessionId.toString())
                        .withUserId(userId.toString())
                        .withStreamId(streamId))
                 .withPayloadOf("Example Value", "exampleField")
                 .build();

