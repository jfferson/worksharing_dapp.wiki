## architecture

### basic level network model for service provision

adding more complexity, related to more complex services, would require a different model, however for the most basic level it is assumed that the low computational requirements it only necessary that:

* the network involves both service providers and clients and nodes for both are setup on registration, third parties are welcomed but negotiating computational resource is an unnecessary burden
* involved scores and the displaying of that content and association must be on blockchain consensus
* a separate web service, involving just a pair of service provider and client is kickstarted after they reach accord
* in the end, the client or provider, by a locally running process connected to the blockchain, are provided with the option of giving score and opinion to the other side, to be recorded on the chain
* further levels for service provision could also be advertised through this network

## payments

## identification for services

## knowledge system

## user interface

## suggestion of new protocol for distributed ledger

It is something I am still developing and I intend to test it with the substrate framework I mentioned for simplifying development, I will call it "proof-of-necessity", to try giving answer to the issues of waste of computation on blockchain, based on a principle of "just as needed", furthermore most current development of cryptocurrencies actually share one of the greatest problem of the currencies to which they are proposed as alternatives, of descontroled especulation, by the way, if for any reason one would want an alternative, that may be the greatest, also somewhat related to it is that in practice currently, Distributed Ledger works as the opposite of the widely used principle of zero cost abstractions, the frameworks available for Web3 guarantee that one would pay the highest cost, independently of the necessities of the implementation, expansion of monetary trade takes over the practicability of implementations. Some things that I propose as solutions to the question of incentive are 1: as in [SFTF](https://www.shawntabrizi.com/substrate/substrate-feeless-token-factory/), creation of a fund for computation, but instead of crypto being created after mining, it would be created by contracts for computation, for any expected end, then only validated by mining, the contracts then could provide some penalty on the gains in the case that the validation is compromised. 2: we can recognize that bringing provision of well utilized services to the network itself generates demands and therefore it would be the opportunity for growth in such paradigm and for the generation of new contracts, therefore money. It means that not only the miners should receive crypto but also those that bring demand to the network by the offering of innovative services and it is part of the reason for the proposed fund. 3: pairs of request and answer could be used for training AI models and as such provide a further monetization for the network and for reward, that could even provide some rewards even for regular users.

In conclusion it could be possible to offer rewards not only based on already existing property (ie: computing infraestructure) and its offering for support, but also for the good use of the network in general, and those are just some of the ways could thought of in a limited time and the waste of computation is based on the reproduction of one of the greatest issues of regular finance, of descontroled especulation, what compromises the value for the whole technology of crypto and "just as needed" can even provide more and more diverse opportunities

### information for accounting based on execution

the Rust language includes support for instrumentation based coverage as described in https://doc.rust-lang.org/rustc/instrument-coverage.html , that can be used for counting the completion of functions, that information will have a central role on regulating the contracts as a ballast for the currency. The value for those completions will be based on democratic consensus and will be provided interfaces for configuration and testing before reaching release stage

## private forum

a first step for developing a private p2p forum and other apps could be integration of briar and the gun protocol, bellow is possibly (bot message) some information I received about how it could be achieved

"<avon> Briar's built on a sync protocol called Bramble which can be used to make p2p apps utilizing the encryption layer and contact system Briar uses. A good starting point would probably be to check out Bramble's documentation: 
https://code.briarproject.org/briar/briar-spec/-/tree/master/

Also, Bramble abstracts away the actual transport layer that you use, and allows for transport "plugins" to be added. If you're looking to add Gun networking to bramble you can take a look at how the other transport plugins work for inspiration: https://code.briarproject.org/briar/briar/-/tree/master/bramble-java/src/main/java/org/briarproject/bramble/plugin"

## about development and colaboration

an integration of tree-sitter and sigma can be useful for program comprehension, a start could be focused on function names, the part of converting the names for use on the ontology is more or less resolved