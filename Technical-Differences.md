Cobweb is based on principles from [Web Monetization](https://webmonetization.org/) and is mostly compatible with its API. (In practice, things will work as you expect - exclusive content will be unlocked and `document.monetization` will be updated with events.) However, there are some core differences:

## Cryptocurrency Networks

Web Monetization is based on the [XRP](https://ripple.com) chain, with [Coil](https://coil.com) as an intermediary for withdrawing payments and managing refilling your account.

Cobweb, on the other hand, is based on streamed micropayments with [Superfluid.finance](https://www.superfluid.finance/) on the [Ethereum](http://ethereum.org/) chain. Cobweb itself does not have a deployed smart contract, and relies on the Superfluid contracts, which have been thoroughly audited.

## Authentication and Payment Handling

Web Monetization requires you to have a [Coil](https://coil.com) account, as well as a [payment pointer](https://paymentpointers.org/) through a [wallet provider](https://webmonetization.org/#wallets).

Cobweb requires you to have an Ethereum address and a [MetaMask](https://metamask.io/) wallet. (Note: additional wallet support is planned.)

## JavaScript API and Receiving Payments

Cobweb's JavaScript API is largely the same as the [Web Monetization](https://webmonetization.org/docs/api) API. Cobweb emits the same events with the same datatypes, albeit with ENS or Ethereum addresses instead of payment pointers.

Cobweb does not conform to the WM API in one notable way - receiving payments. Because the Ethereum blockchain handles the payments, Cobweb cuts out the payment provider and hence the complex [receiving infrastructure](https://webmonetization.org/docs/receiving/). For example, the `requestId` sent with each event is not a [STREAM protocol](https://webmonetization.org/docs/receiving/#stream-protocol)-adherent ID, but an UUID.

For developers, this should not make a significant difference. The payments will be processed by the blockchain, and Cobweb optimistically emits the payment events. If you wish to ensure a payment stream has initiated, you can directly access the streams GraphQL with Superfluid's [Subgraph](https://api.thegraph.com/subgraphs/name/superfluid-finance/).
