# Aptos React Adapter — Developer Reference

A complete guide to integrating the Aptos Wallet Adapter into a React dapp, covering setup, wallet connection, sending transactions, querying balances, signing messages, and network management.

---

## Table of Contents

1. [Installation & Setup](#1-installation--setup)
2. [Initialising the Provider](#2-initialising-the-provider)
3. [Consuming the Hook](#3-consuming-the-hook--usewallet)
4. [Wallet Connection & Disconnection](#4-wallet-connection--disconnection)
5. [Querying Wallet Balances](#5-querying-wallet-balances)
6. [Sending Transactions](#6-sending-transactions)
7. [Separating Sign & Submit](#7-separating-sign--submit)
8. [Simulating Transactions](#8-simulating-transactions)
9. [Signing & Verifying Messages](#9-signing--verifying-messages)
10. [Network Management](#10-network-management)
11. [Displaying Available Wallets](#11-displaying-available-wallets)
12. [Mobile Deep-Link Support](#12-mobile-deep-link-support)
13. [Full `useWallet` API Reference](#13-full-usewallet-api-reference)

---

## 1. Installation & Setup

Install the React adapter and the TypeScript SDK together. The SDK is needed for constructing `Aptos` client instances and typed constants.

```bash
npm install @aptos-labs/wallet-adapter-react @aptos-labs/ts-sdk
```

> **Note:** All AIP-62 compatible wallets are detected automatically without any extra per-wallet packages.

---

## 2. Initialising the Provider

Wrap your application (or the relevant subtree) with `AptosWalletAdapterProvider`. This single provider enables every child component to access wallet state via `useWallet`.

```tsx
// src/components/WalletProvider.tsx
import { AptosWalletAdapterProvider } from "@aptos-labs/wallet-adapter-react";
import { Network } from "@aptos-labs/ts-sdk";
import { PropsWithChildren } from "react";

export const WalletProvider = ({ children }: PropsWithChildren) => {
  return (
    <AptosWalletAdapterProvider
      autoConnect={true}                      // Reconnect last wallet on reload
      dappConfig={{
        network: Network.MAINNET,             // Target network
        aptosApiKeys: {
          mainnet: process.env.APTOS_API_KEY_MAINNET,
        },
        aptosConnectDappId: undefined,        // Optional: AptosConnect dApp ID
      }}
      onError={(error) => {
        console.error("Wallet adapter error:", error);
      }}
    >
      {children}
    </AptosWalletAdapterProvider>
  );
};
```

**Provider props:**

| Prop | Type | Description |
|---|---|---|
| `autoConnect` | `boolean` | Re-connects the most recently used wallet on page load |
| `dappConfig.network` | `Network` | The network your dapp targets (`MAINNET`, `TESTNET`, `DEVNET`) |
| `dappConfig.aptosApiKeys` | `object` | API keys per network for enhanced rate limits |
| `dappConfig.aptosConnectDappId` | `string \| undefined` | Optional AptosConnect social-login dApp ID |
| `onError` | `(error) => void` | Global error handler for adapter errors |

---

## 3. Consuming the Hook — `useWallet`

Import and destructure `useWallet` anywhere inside the provider tree.

```tsx
import { useWallet } from "@aptos-labs/wallet-adapter-react";

const {
  // State
  account,
  connected,
  isLoading,
  network,
  wallet,
  wallets,
  notDetectedWallets,
  // Actions
  connect,
  disconnect,
  signAndSubmitTransaction,
  signTransaction,
  submitTransaction,
  signMessage,
  signMessageAndVerify,
  changeNetwork,
} = useWallet();
```

---

## 4. Wallet Connection & Disconnection

```tsx
import React from "react";
import { useWallet, WalletName } from "@aptos-labs/wallet-adapter-react";

export const WalletConnectButton = () => {
  const { connect, disconnect, account, connected } = useWallet();

  const handleConnect = async () => {
    try {
      // Replace "Petra" with any wallet name from the wallets list
      await connect("Petra" as WalletName<"Petra">);
    } catch (error) {
      console.error("Connection failed:", error);
    }
  };

  const handleDisconnect = async () => {
    try {
      await disconnect();
    } catch (error) {
      console.error("Disconnection failed:", error);
    }
  };

  return (
    <div>
      {connected ? (
        <div>
          <p>Connected: {account?.address}</p>
          <p>Public Key: {account?.publicKey as string}</p>
          <button onClick={handleDisconnect}>Disconnect</button>
        </div>
      ) : (
        <button onClick={handleConnect}>Connect Wallet</button>
      )}
    </div>
  );
};
```

`account` shape when connected:

```ts
{
  address: string;
  publicKey: string | string[];   // string[] for MultiEd25519
  minKeysRequired?: number;
  ansName?: string | null;        // Aptos Name Service handle
}
```

---

## 5. Querying Wallet Balances

Balance queries go through the `@aptos-labs/ts-sdk` `Aptos` client — the wallet adapter surfaces the **address**; you fetch chain data separately.

### APT (Native Coin) Balance

```tsx
import { useEffect, useState } from "react";
import { useWallet } from "@aptos-labs/wallet-adapter-react";
import { Aptos, AptosConfig, Network } from "@aptos-labs/ts-sdk";

const aptosClient = new Aptos(new AptosConfig({ network: Network.MAINNET }));

type CoinStore = { coin: { value: string } };
const APT_COIN_STORE = "0x1::coin::CoinStore<0x1::aptos_coin::AptosCoin>";

export const AptBalance = () => {
  const { account, connected } = useWallet();
  const [balance, setBalance] = useState<number | null>(null);

  useEffect(() => {
    if (!connected || !account) return;

    const fetchBalance = async () => {
      const resource = await aptosClient.getAccountResource<CoinStore>({
        accountAddress: account.address,
        resourceType: APT_COIN_STORE,
      });
      // Value is in Octas (1 APT = 100_000_000 Octas)
      setBalance(Number(resource.coin.value) / 1e8);
    };

    fetchBalance().catch(console.error);
  }, [account, connected]);

  if (!connected) return <p>Connect your wallet to see balance.</p>;
  return <p>Balance: {balance !== null ? `${balance} APT` : "Loading…"}</p>;
};
```

### Fungible Asset Balance (FA Standard)

```tsx
const fetchFABalance = async (accountAddress: string, assetType: string) => {
  const balances = await aptosClient.getCurrentFungibleAssetBalances({
    options: {
      where: {
        owner_address: { _eq: accountAddress },
        asset_type: { _eq: assetType },
      },
    },
  });
  return balances[0]?.amount ?? 0;
};
```

### All Token Holdings

```tsx
const fetchOwnedTokens = async (accountAddress: string) => {
  return aptosClient.getAccountOwnedTokens({ accountAddress });
};
```

### Ensuring Fresh Indexer Data

When you need balances that reflect a transaction you just submitted, anchor the query to that transaction's ledger version:

```tsx
const response = await aptosClient.waitForTransaction({
  transactionHash: pendingTx.hash,
});

const tokens = await aptosClient.getAccountOwnedTokens({
  accountAddress: account.address,
  minimumLedgerVersion: BigInt(response.version),
});
```

---

## 6. Sending Transactions

`signAndSubmitTransaction` is the standard one-call flow for most dapps. It prompts the user's wallet, signs, and broadcasts in a single step.

```tsx
import React from "react";
import { useWallet } from "@aptos-labs/wallet-adapter-react";
import { Aptos, AptosConfig, Network } from "@aptos-labs/ts-sdk";

const aptosClient = new Aptos(new AptosConfig({ network: Network.MAINNET }));

export const TransferAPT = () => {
  const { account, signAndSubmitTransaction } = useWallet();

  const handleTransfer = async () => {
    if (!account) throw new Error("No wallet connected");

    const pendingTx = await signAndSubmitTransaction({
      sender: account.address,
      data: {
        function: "0x1::aptos_account::transfer",
        functionArguments: [
          "0xRECIPIENT_ADDRESS",   // recipient address
          100_000_000,             // amount in Octas (1 APT)
        ],
      },
    });

    // Wait for on-chain confirmation
    const confirmedTx = await aptosClient.waitForTransaction({
      transactionHash: pendingTx.hash,
    });

    console.log("Transaction confirmed:", confirmedTx.hash);
  };

  return <button onClick={handleTransfer}>Send 1 APT</button>;
};
```

### Calling a Custom Move Function

```tsx
const callMoveFunction = async () => {
  if (!account) return;

  const pendingTx = await signAndSubmitTransaction({
    sender: account.address,
    data: {
      function: "0xMODULE_ADDRESS::my_module::my_entry_function",
      typeArguments: ["0x1::aptos_coin::AptosCoin"],  // optional type params
      functionArguments: [42, "some_string_arg"],
    },
  });

  await aptosClient.waitForTransaction({ transactionHash: pendingTx.hash });
};
```

### BCS-Encoded Arguments (Advanced)

> ⚠️ BCS transactions are not part of the AIP-62 standard and may not be supported by all wallets. Wrap in a try/catch.

```tsx
import { AccountAddress, U64 } from "@aptos-labs/ts-sdk";

const sendBCSTransaction = async () => {
  if (!account) return;

  try {
    const pendingTx = await signAndSubmitTransaction({
      sender: account.address,
      data: {
        function: "0x1::aptos_account::transfer",
        functionArguments: [
          AccountAddress.from(recipientAddress),
          new U64(100_000_000),
        ],
      },
    });
    await aptosClient.waitForTransaction({ transactionHash: pendingTx.hash });
  } catch (error) {
    console.error("BCS transaction failed or unsupported:", error);
  }
};
```

---

## 7. Separating Sign & Submit

For advanced flows (e.g., fee payers, multi-agent), split the sign and submit steps:

```tsx
import { useWallet } from "@aptos-labs/wallet-adapter-react";
import { Aptos, AptosConfig, Network } from "@aptos-labs/ts-sdk";

const aptosClient = new Aptos(new AptosConfig({ network: Network.MAINNET }));

export const SplitSignSubmit = () => {
  const { account, signTransaction, submitTransaction } = useWallet();

  const handleSplitFlow = async () => {
    if (!account) return;

    // 1. Build the raw transaction via the SDK
    const rawTx = await aptosClient.transaction.build.simple({
      sender: account.address,
      data: {
        function: "0x1::aptos_account::transfer",
        functionArguments: ["0xRECIPIENT", 50_000_000],
      },
    });

    // 2. Sign via the wallet (returns an AccountAuthenticator)
    const senderAuthenticator = await signTransaction(rawTx);

    // 3. Submit signed transaction
    const pendingTx = await submitTransaction({
      transaction: rawTx,
      senderAuthenticator,
    });

    // 4. Confirm
    await aptosClient.waitForTransaction({ transactionHash: pendingTx.hash });
    console.log("Done:", pendingTx.hash);
  };

  return <button onClick={handleSplitFlow}>Sign then Submit</button>;
};
```

---

## 8. Simulating Transactions

Simulate before submitting to preview gas costs and verify correctness without spending gas:

```tsx
import { Aptos, AptosConfig, Network } from "@aptos-labs/ts-sdk";
import { useWallet } from "@aptos-labs/wallet-adapter-react";

const aptosClient = new Aptos(new AptosConfig({ network: Network.MAINNET }));

export const SimulateBeforeSend = () => {
  const { account, signAndSubmitTransaction } = useWallet();

  const handleSimulateAndSend = async () => {
    if (!account) return;

    // Build
    const transaction = await aptosClient.transaction.build.simple({
      sender: account.address,
      data: {
        function: "0x1::aptos_account::transfer",
        functionArguments: ["0xRECIPIENT", 100_000_000],
      },
    });

    // Simulate — only requires the public key, no gas spent
    const [simulation] = await aptosClient.transaction.simulate.simple({
      signerPublicKey: account.publicKey as string,
      transaction,
    });

    console.log("Estimated gas:", simulation.gas_used);
    console.log("Success:", simulation.success);

    if (!simulation.success) {
      throw new Error(`Simulation failed: ${simulation.vm_status}`);
    }

    // Proceed to sign & submit if simulation looks good
    const pendingTx = await signAndSubmitTransaction({
      sender: account.address,
      data: {
        function: "0x1::aptos_account::transfer",
        functionArguments: ["0xRECIPIENT", 100_000_000],
      },
    });

    await aptosClient.waitForTransaction({ transactionHash: pendingTx.hash });
  };

  return <button onClick={handleSimulateAndSend}>Simulate & Send</button>;
};
```

---

## 9. Signing & Verifying Messages

Use `signMessage` to prove wallet ownership off-chain, and `signMessageAndVerify` as a one-step shorthand.

```tsx
import React, { useState } from "react";
import { useWallet } from "@aptos-labs/wallet-adapter-react";

export const SignMessageDemo = () => {
  const { signMessage, signMessageAndVerify, connected, account } = useWallet();
  const [message, setMessage] = useState("");
  const [nonce, setNonce] = useState("");
  const [result, setResult] = useState<any>(null);

  const handleSign = async () => {
    // Returns: { fullMessage, message, nonce, prefix, signature }
    const response = await signMessage({ message, nonce });
    setResult(response);
  };

  const handleVerify = async () => {
    // Returns boolean — true if signature matches connected account
    const isValid = await signMessageAndVerify({ message, nonce });
    console.log("Signature valid:", isValid);
  };

  if (!connected) return <p>Connect wallet first.</p>;

  return (
    <div>
      <p>Address: {account?.address}</p>
      <input
        value={message}
        onChange={(e) => setMessage(e.target.value)}
        placeholder="Message to sign"
      />
      <input
        value={nonce}
        onChange={(e) => setNonce(e.target.value)}
        placeholder="Nonce (random string)"
      />
      <button onClick={handleSign}>Sign</button>
      <button onClick={handleVerify}>Sign & Verify</button>
      {result && <pre>{JSON.stringify(result, null, 2)}</pre>}
    </div>
  );
};
```

---

## 10. Network Management

Read and change the active network. Note that `changeNetwork` is not supported by every wallet (Nightly is one that does support it).

```tsx
import React from "react";
import { useWallet } from "@aptos-labs/wallet-adapter-react";
import { Network } from "@aptos-labs/ts-sdk";

export const NetworkSwitcher = () => {
  const { network, changeNetwork, wallet } = useWallet();

  // Only some wallets support this — always guard
  const supportsNetworkChange = wallet?.name === "Nightly";

  const switchTo = async (target: Network) => {
    try {
      await changeNetwork(target);
    } catch (error) {
      console.error("Network change not supported or failed:", error);
    }
  };

  return (
    <div>
      <p>Current network: {network?.name ?? "Unknown"}</p>
      <p>Chain ID: {network?.chainId ?? "—"}</p>
      <p>RPC URL: {network?.url ?? "—"}</p>

      {[Network.MAINNET, Network.TESTNET, Network.DEVNET].map((n) => (
        <button
          key={n}
          onClick={() => switchTo(n)}
          disabled={!supportsNetworkChange || network?.name === n}
        >
          {n}
        </button>
      ))}

      {!supportsNetworkChange && (
        <p>⚠️ {wallet?.name ?? "This wallet"} does not support network switching.</p>
      )}
    </div>
  );
};
```

---

## 11. Displaying Available Wallets

Use `groupAndSortWallets` to bucket wallets into three clear categories for your UI:

```tsx
import {
  useWallet,
  groupAndSortWallets,
  WalletReadyState,
} from "@aptos-labs/wallet-adapter-react";

export const WalletList = () => {
  const { wallets = [], notDetectedWallets = [], connect } = useWallet();

  const { aptosConnectWallets, availableWallets, installableWallets } =
    groupAndSortWallets([...wallets, ...notDetectedWallets]);

  return (
    <div>
      {/* Social login wallets (e.g. AptosConnect via Google/Apple) */}
      <section>
        <h3>Continue with Social Login</h3>
        {aptosConnectWallets.map((w) => (
          <button key={w.name} onClick={() => connect(w.name)}>
            <img src={w.icon} alt={w.name} width={20} />
            {w.name}
          </button>
        ))}
      </section>

      {/* Installed / loadable browser extension wallets */}
      <section>
        <h3>Installed Wallets</h3>
        {availableWallets.map((w) => (
          <button key={w.name} onClick={() => connect(w.name)}>
            {w.name}
          </button>
        ))}
      </section>

      {/* Wallets not yet installed — link to install */}
      <section>
        <h3>Install a Wallet</h3>
        {installableWallets.map((w) => (
          <a key={w.name} href={w.url} target="_blank" rel="noreferrer">
            Install {w.name}
          </a>
        ))}
      </section>
    </div>
  );
};
```

---

## 12. Mobile Deep-Link Support

On mobile browsers, extension wallets are never detected. Use the `deeplinkProvider` property to redirect users into a wallet's in-app browser instead.

```tsx
import {
  useWallet,
  groupAndSortWallets,
  WalletReadyState,
  isRedirectable,
} from "@aptos-labs/wallet-adapter-react";

const WalletItem = ({ wallet }: { wallet: any }) => {
  const { connect } = useWallet();

  const isInstalled = wallet.readyState === WalletReadyState.Installed;
  const hasMobileDeepLink =
    "deeplinkProvider" in wallet && wallet.deeplinkProvider;

  // On a redirectable mobile view, hide wallets that can't deep-link
  if (!isInstalled && isRedirectable() && !hasMobileDeepLink) return null;

  const handleConnect = () => {
    if (!isInstalled && hasMobileDeepLink && isRedirectable()) {
      // Open the wallet's in-app browser
      window.location.href = `${wallet.deeplinkProvider}${encodeURIComponent(
        window.location.href
      )}`;
    } else {
      connect(wallet.name);
    }
  };

  return <button onClick={handleConnect}>{wallet.name}</button>;
};
```

---

## 13. Full `useWallet` API Reference

### State Fields

| Field | Type | Description |
|---|---|---|
| `connected` | `boolean` | Whether a wallet is currently connected |
| `isLoading` | `boolean` | True during async wallet operations |
| `account` | `AccountInfo \| null` | Address, public key, and optional ANS name |
| `network` | `NetworkInfo \| null` | Active network name, chain ID, and RPC URL |
| `wallet` | `WalletInfo \| null` | Connected wallet's name, icon, and URL |
| `wallets` | `ReadonlyArray<WalletInfo>` | Detected (installed) wallets |
| `notDetectedWallets` | `ReadonlyArray<WalletInfo>` | Wallets in the registry but not installed |

### Action Functions

| Function | Signature | Description |
|---|---|---|
| `connect` | `(walletName: WalletName) => void` | Connect to a specific wallet |
| `disconnect` | `() => void` | Disconnect the active wallet |
| `signAndSubmitTransaction` | `(tx: InputTransactionData) => Promise<PendingTransactionResponse>` | Sign and broadcast in one step |
| `signTransaction` | `(tx: AnyRawTransaction, asFeePayer?, options?) => Promise<AccountAuthenticator>` | Sign only — returns authenticator |
| `submitTransaction` | `(data: InputSubmitTransactionData) => Promise<PendingTransactionResponse>` | Submit a pre-signed transaction |
| `signMessage` | `(payload: SignMessagePayload) => Promise<SignMessageResponse>` | Sign an arbitrary message |
| `signMessageAndVerify` | `(payload: SignMessagePayload) => Promise<boolean>` | Sign and immediately verify |
| `changeNetwork` | `(network: Network) => Promise<AptosChangeNetworkOutput>` | Request a network switch (not universally supported) |

---

> **AIP-62 Compatibility:** All core features above are part of the AIP-62 Modern Wallet Standard. Features marked "not supported by all wallets" (`changeNetwork`, BCS transactions) may throw — always wrap them in try/catch and communicate limitations to users in your UI.