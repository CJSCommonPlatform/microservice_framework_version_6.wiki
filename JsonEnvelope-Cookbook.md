### To create a full JsonEnvelope
        

        final UUID correlationId = randomUUID();
        final UUID sessionId = randomUUID();
        final UUID userId = randomUUID();
        final UUID streamId = randomUUID();
        final String commandName = "notification-added";

        final JsonObject payload = createObjectBuilder()
                .add("exampleField", "Example Value")
                .build();
        final JsonEnvelope command = envelopeFrom(
                metadataWithRandomUUID(commandName)
                        .withClientCorrelationId(correlationId.toString())
                        .withSessionId(sessionId.toString())
                        .withUserId(userId.toString())
                        .withStreamId(streamId)
                        .build(),
                payload
        );