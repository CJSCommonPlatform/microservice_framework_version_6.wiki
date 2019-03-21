
Pojo envelope can be used to request data only when request and response parameters of the method are both pojo envelopes.

    @Handles("example.get-order")
    public Envelope<CakeOrderView> getOrder(final Envelope<SearchCakeOrder> query) {
        return requester.request(query, CakeOrderView.class);
    }

If the method's parameter is JsonEnvelope then the response is also must be JsonEnvelope.

    @Handles("example.search-recipes")
    public JsonEnvelope searchRecipes(final JsonEnvelope query) {
        return requester.request(query);
    }
