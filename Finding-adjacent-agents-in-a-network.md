    Context<Object> context = (Context<Object>) ContextUtils.getContext(this);
    Network network = (Network) context.getProjection(WorldBuilder.jnetwork_id);
    network.getAdjacent(this);