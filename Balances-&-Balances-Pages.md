## About Cobweb Balances

The wallet you access through Metamask is entirely owned and controlled by you. Cobweb **cannot** access funds without your consent. Various Metamask popup windows will appear to confirm any time funds are being requested.

Behind the scenes, Cobweb keeps a custodial wallet (one that your local copy of Cobweb controls, but is **never sent to / controlled by an external server**.) Cobweb asks for permission to use funds from your Metamask wallet to make transactions. This is to avoid having to authorize streams every single time you'd like to begin streaming payments, for a more user-friendly experience. 

After you grant consent for Cobweb to spend tokens on your behalf, the custodial wallet will be responsible for streaming tokens out.

Sometimes, if you limit Cobweb to a certain amount of tokens spent and Cobweb is close to or has spent that amount, Cobweb will ask again to be authorized to make payments on your behalf.

If you'd like to ensure the integrity of your Cobweb wallet and verify you have access, its private key and address are shown in a toggle on the [account page](https://github.com/kewbish/cobweb/wiki/Account-Page). Careful - anyone with access to that wallet will have access to spend whatever amount you've authorized the Cobweb wallet to spend on your behalf, so keep its private key and other information safe.

Balances that are displayed in Cobweb generally refer to Metamask balances. When they refer to Cobweb custodial wallet balances, we try to make this clear. If there's any confusion, feel free to ask on the [discussions board](https://github.com/kewbish/cobweb/discussions).

## Balances Pages

This is the balances page:

![image](https://user-images.githubusercontent.com/45278276/209456050-36677948-3b58-427b-99c2-79cf1589c3fb.png)

It shows the current amount of tokens you hold in your Metamask (not your Cobweb custodial wallet!) wallet. Through the separate buttons, you can upgrade and downgrade tokens. Here's what that looks like:

![image](https://user-images.githubusercontent.com/45278276/209456087-37007999-5c41-42bf-a471-44baa5665b65.png)

Upgrading and downgrading tokens converts normal tokens (like ETH) to 'wrapped' versions of tokens (like ETHx) used by the payments platform Cobweb uses, [Superfluid](https://www.superfluid.finance/). Both wrapped and unwrapped tokens carry the same value and can be converted to and from each other.