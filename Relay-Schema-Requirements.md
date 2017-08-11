## GraphQL

### Relay Vs Apollo

https://blog.graph.cool/relay-vs-apollo-comparing-graphql-clients-for-react-apps-b40af58c1534

### Relay

- need to use nodes with an ID!, this is for quicker search results

- arguments for queries need to be required. I guess it doesn't make sense to graphql how to query otherwise. Not sure if this is a Relay requirement or a Graphql one.
- seen this with books(string not required), returns nothing unless a default value for the channelViewID is set.
- for book(string required), works perfectly fine

- viewer is convention but is not actually required. more info [here](https://github.com/facebook/relay/issues/112)
