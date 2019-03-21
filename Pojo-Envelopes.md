`
    @Handles("example.get-order")
    public Envelope<CakeOrderView> getOrder(final Envelope<SearchCakeOrder> query) {
        return requester.request(query, CakeOrderView.class);
    }
`
`
    @Handles("example.search-recipes")
    public JsonEnvelope searchRecipes(final JsonEnvelope query) {
        return requester.request(query);
    }
`