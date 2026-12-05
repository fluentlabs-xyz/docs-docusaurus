---
title: Move or recover funds from a Fluent ID
sidebar_position: 9
---

# Move or recover funds from a Fluent ID

For people who use a Fluent ID in an app such as Motion. You do not need to write code.

Your Fluent ID is a **smart account**: it holds your funds at the address shown in the app. An exported private key controls that account, but the key has its own, different address. Importing the key into MetaMask opens that second address, which is usually empty. The different address does not mean your funds are lost.

- [Funds on Fluent: send without exporting a key](#funds-on-fluent).
- [Funds sent to your Fluent ID on Ethereum: recover them on Ethereum](#funds-on-ethereum).

## Funds on Fluent {#funds-on-fluent}

You do not need the private key to send these funds.

1. Open [connect.fluent.xyz](https://connect.fluent.xyz) and sign in with the same Fluent ID you use in the app.
2. Click **Send**, choose the token and enter the amount. Use **Max** to select the full balance.
3. Enter your destination wallet address in **To**. Check that the destination accepts the token on the Fluent network shown under **Network**.
4. Click **Send** followed by the token symbol, such as **Send ETH**, and confirm any transaction review that appears.

The funds arrive on the Fluent network shown in the form. Send does not move them to Ethereum.

## Funds sent on Ethereum {#funds-on-ethereum}

If you sent ETH or an ERC-20 token to your Fluent ID address on Ethereum, the smart account has the same address there. The recovery tool can open that account and send the funds to your wallet **on Ethereum**.

Use a computer. You need your recovery JSON, the exported private key and ETH on Ethereum to pay **gas**, the network transaction fee. Keep the recovery tab open until you finish, and do not use the key in another wallet during recovery.

Screenshots show generated example accounts with simulated balances and fees. Use the addresses and costs shown in your own recovery session, not those in the screenshots.

:::warning Keep your private key private

Never share your private key with anyone, including the Fluent team. Use only the recovery page linked below or a trusted copy downloaded from Fluent Connect. The recovery tool signs on your device: it keeps the key in memory and never saves or transmits it. It still needs an internet connection to read balances and send signed transactions.

:::

### Save the recovery data and export the key

1. Open [connect.fluent.xyz](https://connect.fluent.xyz) and sign in with the same Fluent ID.
2. Click your address at the top right, then **Export private key**.
3. Expand **Recovery kit (optional)** and click **Recovery data** to download a `.json` file. This file contains public account details, not the private key. Save it even if you already exported the key.
4. Select **I understand and want to see my private key**, then click **Continue**. This opens Privy's key export dialog. Complete any identity confirmation it requests and copy your key. If you already have the key, you only need the JSON from step 3.

### Open the account on Ethereum

1. In a new tab, open [the recovery tool](https://connect.fluent.xyz/aa-recovery.html).
2. Choose your `.json` file under **Recovery JSON**. Then set **Network** to **Ethereum Mainnet**. Loading the file selects its original Fluent network, so change the network after loading it. **Network RPC URL** fills in automatically.

   ![Recovery JSON loaded with separate AA and Owner addresses, Ethereum Mainnet selected, and the private key field empty.](/img/fluent-connect/recovery-ethereum-network.png)

3. Paste the key into **Exported owner private key**, then click **Verify and open account**. The key field clears after verification.
4. Check that **AA** matches the address you sent the funds to. **AA** is your smart account; **Owner** is the key's address. Check that the gas notice below the balances says to top up the owner on **Ethereum Mainnet**. If it says Fluent, refresh the page, reload the JSON, choose **Ethereum Mainnet** and verify again. If there is no **Network** field, refresh before proceeding.

### Fund gas and activate the account

1. Send ETH **on Ethereum** to the **Owner** address shown after loading the JSON. The tool also repeats this address in the gas notice. Gas is paid from Owner, separately from the funds held at AA.

   ![Opened account showing ETH held by AA, zero Owner ETH for gas, and a notice naming the different owner address to fund on Ethereum Mainnet.](/img/fluent-connect/recovery-aa-owner.png)

2. Keep the tab open. Allow about a minute for the deposit, then click **Refresh balances** until **Owner ETH for gas** shows the ETH.
3. If **Account** says **not deployed yet**, click **Review account activation**. Check **Network: Ethereum Mainnet** and **Maximum gas cost** in the review near the bottom of the page, then click **Confirm and send**. Wait for **Confirmed**. Activation opens the existing account at the same address; it does not move the funds. If **Account** already says **active**, skip activation.

   ![Account activation review on Ethereum Mainnet showing that no assets move, an example maximum gas cost paid by Owner, and Confirm and send.](/img/fluent-connect/recovery-activation-review.png)

Activation takes about 190,000 gas, by an estimate made in December 2026. A transfer costs additional gas. At gas prices below about 3 gwei, 0.002 ETH is a starting budget for activation and a transfer, not a guaranteed total. Higher prices or a more expensive token transfer need more. Use the tool's **Maximum gas cost** for each operation; top up Owner if it reports insufficient ETH.

### Transfer the funds

1. For ETH, leave **ERC-20 contract (leave empty for ETH)** empty. For a token, enter its contract address **on Ethereum**; for USDC it is `0xA0b86991c6218b36c1d19D4a2e9Eb0cE3606eB48`. Click **Read token balance** to load the selected asset's current balance.
2. Enter your own wallet address in **Recipient wallet address**. Use a wallet you control, not an exchange deposit address, and check that it accepts the asset on Ethereum.
3. Click **Use full AA balance**, then **Review transfer**.
4. Check the asset, amount, recipient, **Network: Ethereum Mainnet** and **Maximum gas cost**. Click **Confirm and send** and wait for **Confirmed**. Each ERC-20 token needs its own transfer.

   ![Example TEST token transfer review showing the amount, AA address, recipient, token contract, Ethereum Mainnet, maximum gas cost, and Confirm and send.](/img/fluent-connect/recovery-token-transfer-review.png)

5. When all transfers are confirmed, click **Clear fields** and close the tab.

If a transaction is slow or confirmation times out, wait and open its transaction link to check the status. Do not resend while it may still be pending.

The tool supports ETH and standard ERC-20 tokens on Ethereum Mainnet, Fluent Mainnet and Fluent Testnet for the supported Fluent ID account configuration. It stops if the account configuration or owner does not match. NFTs and nonstandard tokens are not supported. Other chains are not supported by this tool.

## Avoid sending to the wrong network

The Fluent ID address shown in your app is for receiving funds on Fluent. To bring funds from Ethereum, sign in at [connect.fluent.xyz](https://connect.fluent.xyz) and use **Bridge**. A plain transfer on Ethereum leaves the funds on Ethereum, even when the destination address is the same.
