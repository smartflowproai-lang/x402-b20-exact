# Scheme proposal: `exact` settlement for B20 native tokens on Base (`assetTransferMethod: "b20"`)

Status: Draft for discussion, written against the published B20 interfaces on activation day.

Author note: all B20 claims below cite the canonical interfaces published by Base at
`github.com/base/base-std` (`src/interfaces/IB20.sol`, `IB20Factory.sol`), as of 2026-07-07.
All x402 claims cite `github.com/x402-foundation/x402`, `specs/schemes/exact/scheme_exact_evm.md`,
as of 2026-07-07. Nothing in this draft has been exercised against the live precompile yet,
B20 features activated on Base mainnet on July 8, 2026 at 21:56 UTC, block 48379215 (the operational schedule said 18:00 UTC; consensus said otherwise).

---

## 1. Motivation

Base's Beryl upgrade introduces B20, a native token standard implemented as Rust precompiles and
explicitly targeted at stablecoin, real-world asset, and long-tail token issuers. The stablecoin
variant is shaped for payment money: fixed 6 decimals matching USDC (`IB20Factory.sol:17`,
`IB20Factory.sol:110`), an immutable self-declared `currency` code (`IB20Factory.sol:33-34`), and
compliance-grade policy gates on transfer participants. If stablecoin issuers adopt B20, a
meaningful share of the exact class of assets that x402 exists to move will live behind this
interface. x402 should be able to settle there.

Today it cannot, at least not in the form the protocol recommends. The `exact` scheme on EVM
defaults to EIP-3009 `transferWithAuthorization` (`scheme_exact_evm.md`, method table and the
default rule: "If no `assetTransferMethod` is specified in `PaymentRequired.extra`, clients should
default to `eip3009`"), and B20 does not implement EIP-3009 at all. The fallback paths carry real
costs on B20, detailed in section 2. Meanwhile B20 ships something the current x402 schemes lack
and work around off-chain: a native, indexed, 32-byte memo attached to transfers
(`event Memo(address indexed caller, bytes32 indexed memo)`, `IB20.sol:140`), which can bind a
settlement to the exact payment requirements it discharges, on-chain and queryable by anyone. This
draft proposes a B20 asset transfer method for the `exact` scheme that restores gasless settlement
for EOA clients and uses the memo to make every settlement a verifiable commitment to the 402 offer
it paid for.

## 2. Current limitation, with receipts

The `exact` scheme on EVM offers three asset transfer methods (`scheme_exact_evm.md`, summary
table): `eip3009` (recommended), `permit2` (universal fallback), and `erc7710` (smart account
delegation). Their status on B20:

**2.1. `eip3009`: impossible.** `IB20.sol` is "The base Solidity surface every Base-native token
(B-20) implements" (`IB20.sol:5-8`). `transferWithAuthorization` does not appear anywhere on that
surface. There is no authorization-style transfer entry point of any kind. The recommended and
default method has no substrate on B20.

**2.2. `permit2`: reachable for EOAs only, with friction, and it discards the memo.** B20 does
implement permit, but it is EIP-2612, not EIP-3009 (`IB20.sol:598-599`), and it is explicitly
restricted: "EOA signatures only; ERC-1271 contract signatures are NOT supported"
(`IB20.sol:584-585`). Consequences for the documented Permit2 flow (`scheme_exact_evm.md`,
Phase 1):

- Option A (direct approval) requires a prior on-chain `approve(Permit2)` transaction paid by the
  client in ETH, which breaks the gasless property for exactly the long-tail users x402 targets.
- Option C (`eip2612GasSponsoring`, `x402ExactPermit2Proxy.settleWithPermit`) works in principle
  for EOA clients, because B20's permit is EIP-2612 with an ERC-5267 domain (`IB20.sol:601-621`).
  This is the one path by which x402 might settle on B20 today without protocol changes, and this
  draft says so plainly. But it excludes every smart account: an ERC-4337 or ERC-7579 wallet
  cannot produce the EOA ECDSA signature that `IB20.sol:584-585` demands, and ERC-1271 is
  explicitly unsupported. It also routes value through two external contracts (Permit2 plus the
  proxy), neither of which has been exercised against the B20 precompile, and the resulting
  transfer is a plain `transferFrom` with no `Memo` event, so the payment-to-resource binding that
  B20 offers natively is thrown away.
- On any B20 token with a configured `TRANSFER_EXECUTOR_POLICY`, the Permit2 contract itself is
  the executor ("Policy slot consulted against `msg.sender` on `transferFrom` when distinct from
  `from`", `IB20.sol:234-235`) and would need to be policy-authorized by every issuer.

**2.3. `erc7710`: possible in principle, heavy in practice.** The delegation route settles via a
plain `transfer(payTo, amount)` executed by the delegator account (`scheme_exact_evm.md`, Phase 4),
which B20 supports. But it presumes a delegation-capable smart account and an established
delegation, and note the irony: the clients rich enough to run ERC-7710 delegation are smart
accounts, which are exactly the clients B20's permit locks out of the cheaper paths. It also emits
no `Memo` unless the delegation's `executionCallData` is taught to call `transferWithMemo`, which
no current facilitator constructs.

**Summary.** The recommended method is impossible, the universal fallback is EOA-only on B20 and
memo-blind, and the smart account method is niche. A B20-native method is justified.

## 3. Proposed scheme: `assetTransferMethod: "b20"` under `exact`

Working name: `b20` as an `AssetTransferMethod` within the existing `exact` scheme, following the
scheme's own extension pattern (the method table in `scheme_exact_evm.md` is explicitly a
dispatch on token capabilities). A standalone scheme name `b20-exact` is the fallback if
maintainers prefer not to grow the method table; the wire payloads below are identical either way.

### 3.1 Actors and trust model

Identical to `exact` on EVM: "the Facilitator (server) pays the gas, but the Client (user)
controls the exact flow of funds via cryptographic signatures. ... In all cases, the Facilitator
cannot modify the amount or destination. They serve only as the transaction broadcaster"
(`scheme_exact_evm.md`, Summary). The scheme adds one on-chain component:

**`x402B20ExactProxy`**, a small immutable settlement contract, deployed via CREATE2 to the same
address on all B20-bearing networks, mirroring the existing requirement for
`x402ExactPermit2Proxy` (`scheme_exact_evm.md`: "This contract will be deployed to the same
address across all supported EVM chains using CREATE2"). The proxy exists because EIP-2612 permit
signatures authorize a spender, not a destination (`Permit(owner,spender,value,nonce,deadline)`
carries no `to`), so destination integrity must be enforced by the spender contract, the same
"witness" reasoning that produced `x402ExactPermit2Proxy` (`scheme_exact_evm.md`, Phase 2:
"This Proxy enforces that funds are only sent to the `witness.to` address").

### 3.2 The memo: a deterministic requirements digest

The 32-byte memo is computed from the payment requirements the resource server published in its
402 response, using the same canonicalisation pin as the `attribution-ref` evidence family
(`urn:x402:canonicalisation:jcs-rfc8785-v1`, RFC 8785 JCS + SHA-256):

```
requirements_digest_preimage = JCS({
  "amount":   "<accepted.amount, canonical decimal string>",
  "asset":    "eip155:<chainId>:<EIP-55 token address>",
  "payTo":    "eip155:<chainId>:<EIP-55 payTo address>",
  "resource": "<canonical resource URL, https only, lowercase host, no fragment>"
})
memo = SHA-256(requirements_digest_preimage)        // raw 32 bytes on-chain
```

In JSON contexts (receipts, attestations) the same value is spelled `"sha256:" + hex`, matching
the `attribution_ref` convention.

Properties, stated precisely:

- **Deterministic from public data.** Every preimage field is present in the 402 response
  (`accepted.amount`, `accepted.asset`, `accepted.payTo`, `resource.url` per the PaymentPayload
  shape in `scheme_exact_evm.md`). Any third party holding the 402 bytes can recompute the
  expected memo without cooperation from client, server, or facilitator.
- **Per-offer, not per-payment.** Two payments discharging the same offer carry the same memo.
  Uniqueness and replay protection live in the signed authorization (3.4), not in the memo. This
  is a deliberate choice, discussed in sections 4 and 6.
- **Cheap to query.** Both `Memo` fields are indexed (`IB20.sol:140`), so
  `eth_getLogs(address=asset, topics=[MEMO_TOPIC0, null, memo])` returns every settlement of a
  given offer directly. The paired funds movement is the immediately preceding log:
  "Emitted ... immediately after the underlying `Transfer` event" (`IB20.sol:138-139`).

### 3.3 Flow, step by step

1. **Client requests the resource.** Resource server replies `402` with an `accepts[]` entry:

```json
{
  "scheme": "exact",
  "network": "eip155:8453",
  "amount": "10000",
  "asset": "0xB200000000000000000001aabbccddeeff001122",
  "payTo": "0x209693Bc6afc0C5328bA36FaF03C514EF312287C",
  "maxTimeoutSeconds": 60,
  "extra": {
    "assetTransferMethod": "b20",
    "name": "Example USD",
    "version": "1",
    "proxy": "0x<canonical x402B20ExactProxy address>"
  }
}
```

`extra.name` is the token's live EIP-712 domain name and `extra.version` is the constant `"1"`
that every B20 reports via ERC-5267 (`IB20.sol:605`, "version Constant `\"1\"`"). Servers SHOULD
populate `extra.name` from a live `eip712Domain()` call rather than a cache, because `updateName`
rotates the domain (`IB20.sol:181-183`).

2. **Client computes `memo`** per 3.2 from the accepted entry and the resource URL.

3. **Client signs two EIP-712 messages** (both plain ECDSA, which is all B20 accepts):

   a. An EIP-2612 `Permit` over the token's own domain:
      `Permit(owner=client, spender=proxy, value=amount, nonce=token.nonces(client), deadline)`.
      The token's permit nonce is read via `nonces(owner)` (`IB20.sol:577-582`).

   b. A `B20TransferAuthorization` over the proxy's domain:

```
B20TransferAuthorization(
  address from,       // client
  address to,         // payTo, verbatim from accepted
  uint256 value,      // amount, verbatim from accepted
  address asset,      // token address, binds the authorization to one token
  bytes32 memo,       // requirements digest per 3.2
  uint256 validAfter,
  uint256 validBefore,
  bytes32 nonce       // 32 random bytes, single use, EIP-3009 style
)
```

4. **Client retries the request** with a `PAYMENT-SIGNATURE` header whose payload carries both
   signatures and both parameter sets:

```json
{
  "payload": {
    "permitSignature": "0x...",
    "permit": { "value": "10000", "deadline": "1783540000" },
    "authorizationSignature": "0x...",
    "authorization": {
      "from": "0x857b...", "to": "0x2096...", "value": "10000",
      "asset": "0xB200...", "memo": "0x5f3a...",
      "validAfter": "1783533600", "validBefore": "1783533660",
      "nonce": "0xf374..."
    }
  }
}
```

5. **Facilitator verification** (order matters):
   1. Recover `authorizationSignature` to `authorization.from`; recover `permitSignature` against
      the token's live `eip712Domain()` to the same address.
   2. Check `authorization.to == accepted.payTo`, `authorization.value == accepted.amount`,
      `authorization.asset == accepted.asset`, and recompute `memo` from the requirements,
      rejecting on mismatch.
   3. Check the asset is a B20 by address prefix or `IB20Factory.isB20` (`IB20Factory.sol:180`).
   4. Check balance via `balanceOf`, and check the validity window.
   5. Check policy exposure: read `policyId(TRANSFER_SENDER_POLICY)` for the client,
      `policyId(TRANSFER_RECEIVER_POLICY)` for `payTo`, and `policyId(TRANSFER_EXECUTOR_POLICY)`
      for the proxy (`IB20.sol:536`, slots at `IB20.sol:222-239`). A non-zero executor policy that
      denies the proxy is a hard fail with a distinct error code, so servers learn their token's
      issuer must authorize the canonical proxy.
   6. Simulate `proxy.settleWithPermit(...)` and reject on revert, including
      `ContractPaused(TRANSFER)` (`IB20.sol:44-47`, `IB20.sol:285`) and
      `PolicyForbids` (`IB20.sol:94-98`).

6. **Settlement.** Facilitator submits one transaction:

```solidity
function settleWithPermit(
    EIP2612Permit calldata p,              // value, deadline, v, r, s
    B20TransferAuthorization calldata a,
    bytes calldata authSignature
) external {
    require(block.timestamp >= a.validAfter,  "AuthorizationNotYetValid");
    require(block.timestamp <= a.validBefore, "AuthorizationExpired");
    require(!usedNonces[a.from][a.nonce],     "AuthorizationReused");
    usedNonces[a.from][a.nonce] = true;
    require(_recoverAuth(a, authSignature) == a.from, "InvalidAuthorization");
    IB20(a.asset).permit(a.from, address(this), p.value, p.deadline, p.v, p.r, p.s);
    IB20(a.asset).transferFromWithMemo(a.from, a.to, a.value, a.memo);
}
```

   `transferFromWithMemo` is `IB20.sol:368`. A companion `settle(...)` without the permit leg
   serves clients that already hold a standing allowance to the proxy (`approve` is ungated by
   policy or pause, `IB20.sol:316`).

7. **Resulting log sequence in the settlement transaction**, from the token address:
   `Approval(client, proxy, value)` (permit, `IB20.sol:135-136`), then
   `Transfer(client, payTo, value)`, then `Memo(proxy, memo)` at `Transfer.logIndex + 1`
   (`IB20.sol:138-140`). The facilitator returns the transaction hash in `PAYMENT-RESPONSE` and
   the server releases the resource.

8. **Independent verification, the new capability.** Anyone holding the 402 bytes can now confirm
   settlement with one `eth_getLogs` call and zero trust in the facilitator: filter the token
   address for `Memo` topic0 `0x6989f5818dcfd11f8cd53b27c94cec33dae1589735f03e639cba54553a1825e8`
   with topic2 equal to the recomputed digest, take the preceding `Transfer`, and check
   `to == payTo` and `amount == amount`. Checking `Memo.caller == proxy` (topic1) additionally
   proves the transfer went through the authorization path rather than being a lookalike, because
   nothing reaches `transferFromWithMemo` via the canonical proxy without a valid client
   signature over that exact `(to, value, asset, memo)` tuple.

### 3.4 What the native improvement would look like

This scheme needs a proxy and two signatures only because B20's permit cannot carry a destination.
If Base extended the B20 surface with an EIP-3009 style entry point, one signature would suffice
and the proxy would disappear:

```solidity
function transferWithAuthorizationAndMemo(
    address from, address to, uint256 value,
    uint256 validAfter, uint256 validBefore, bytes32 nonce,
    bytes32 memo, uint8 v, bytes32 r, bytes32 s
) external;
```

This draft is written so that the payload shape survives that upgrade: `authorization` already
matches the EIP-3009 parameter set plus `asset` and `memo`. The proxy is the bridge, not the
destination.

## 4. Security considerations

**Replay.** Three layers. The permit is single-use by the token's own nonce, "Incremented by 1 on
each successful `permit`" (`IB20.sol:578`). The authorization is single-use by the proxy's
`usedNonces` set, with EIP-3009 style random 32-byte nonces so client wallets need no on-chain
nonce reads. The pair is atomic within `settleWithPermit`, so a re-broadcast of the same
transaction fails on both the consumed permit nonce (`InvalidSigner` path, `IB20.sol:112-116`, or
allowance exhaustion) and the consumed authorization nonce. Cross-token replay is blocked by
`asset` inside the signed authorization, and cross-chain replay by `chainId` in both EIP-712
domains, where the token side recomputes its separator per call precisely to track forks
(`IB20.sol:572-575`).

**What the memo binds, and what it does not.** The memo is public the moment it first lands
on-chain, and `transferWithMemo` is permissionless (`IB20.sol:357`), so anyone can emit any memo
value afterward, and even before, since the digest is computable from a public 402. Therefore:

- The memo alone proves nothing. A verifier MUST check the conjunction: token address is the
  offer's asset, preceding `Transfer` has `to == payTo` and `amount == amount`, and the `Memo`
  event sits at `Transfer.logIndex + 1` from the same address.
- With `caller == proxy` added, the statement strengthens to "the holder of `from`'s key signed
  an authorization for exactly this offer digest", because the canonical proxy emits a memo only
  from a verified `B20TransferAuthorization`.
- Without the caller check, a memo-matching transfer of the right amount to the right `payTo` is
  still a valid payment economically (the money arrived), it just carries no signature-backed
  claim about which offer the payer meant. Resource servers doing their own watching SHOULD
  treat proxy-called settlements as authoritative and anything else as manual-review.
- Memo copying by third parties onto unrelated transfers is noise, not forgery, under the rules
  above, but it is cheap noise. Analytics built on memo occurrence counts rather than the full
  conjunction will be gameable, a warning that also applies to our own measurement work.

**Front-running and griefing.** The settlement transaction is self-contained and
destination-bound, so a mempool copycat can only pay the client's bill for them, as with
EIP-3009. The real grief vector is the client racing the facilitator: the client can invalidate
the pending permit by submitting any other permit first, bumping the token nonce, and the
facilitator eats the gas of a reverting transaction. This is the same race the `exact` spec
already documents for ERC-7710 ("the client invalidates their delegation between simulation and
transaction execution", `scheme_exact_evm.md`, Security Considerations) and the same mitigations
apply: private mempool submission, simulate immediately before broadcast, reputation on repeat
offenders.

**Issuer-side risk, new on B20.** A B20 issuer can pause transfers (`ContractPaused(TRANSFER)`,
`IB20.sol:285`) or flip a policy that denies the sender, the receiver, or the proxy as executor,
between verification and settlement, and `updatePolicy` "Takes effect immediately"
(`IB20.sol:538-547`). Facilitators MUST treat verify-time policy reads as advisory and rely on
simulation plus revert handling at settle time. The distinct `PolicyForbids(scope, policyId)`
error (`IB20.sol:94-98`) should be surfaced to the resource server verbatim, since remediation
(issuer allowlists the proxy) is on the issuer, not the client.

**Domain rotation.** `updateName` changes the token's EIP-712 domain and emits
`EIP712DomainChanged` (`IB20.sol:181-183`). A permit signed before a rename fails after it.
Facilitators SHOULD refresh `eip712Domain()` on `InvalidSigner` reverts and ask the client to
re-sign rather than retrying.

**Refunds.** Out of scope for the settlement scheme itself. A workable convention is a reverse
transfer `payTo -> from` via `transferWithMemo` carrying the same requirements digest, which makes
refunds land in the same `getLogs` query as payments, distinguishable by direction. This is listed
as an open question because refund semantics (full, partial, who signs) deserve their own
discussion.

## 5. Compatibility with `attribution_ref_v1`

The requirements digest is deliberately an instance of the same construction as `attribution_ref`
(`github.com/smartflowproai-lang/x402-attribution-ref`): RFC 8785 JCS canonicalisation, SHA-256,
CAIP-10 `eip155` addresses in EIP-55 form, the canonical URL profile for the resource, and the
`sha256:` spelling in JSON carriers. That buys three concrete things:

1. **One evidence chain from probe to settlement.** An `x402:payto-operator/v1` attestation on the
   `signed_*` rungs freezes the exact 402 response-body bytes as a bound observation
   (`attribution-ref-extension.md` section 3). Those same bytes contain every field of the memo
   preimage. So a verifier holding the attestation artifact can recompute the expected memo and
   walk directly to the on-chain settlements of that observed offer, with no new trust
   assumptions: observation hash proves what the endpoint offered, memo query proves what got
   paid against it.

2. **Attribution edges gain a settlement leg.** Today the `payto-operator` edge ends at "this
   endpoint names this payTo". With memo-bound settlements, "and these N transfers, totalling X,
   discharged offers of exactly this shape" becomes a recomputable statement, candidate material
   for a future `x402:offer-settlement/v1` edge in the registry, one ref per (observation,
   settlement transaction) pair.

3. **Measurement stops guessing.** Current payment-to-resource correlation on x402/EVM is
   heuristic: timing, amounts, `payTo` reuse. The memo replaces the heuristic with an equality
   check, per-offer demand is a `getLogs` filter, and the `Memo.caller` field separates
   client-signed settlements from executor traffic. The scheme is worth proposing on settlement
   grounds alone, but it also makes the x402 economy on B20 measurable at a precision the ERC-20
   side never had.

## 6. Limitations and open questions

1. **Nothing here has touched the live precompile.** B20 activated July 8, 2026 at 21:56 UTC (block 48379215).
   The interfaces are published and this draft cites them line by line, but gas costs are
   unpublished (the spec says only that precompiles are cheaper than EVM contracts), the
   production factory's parity with the reference mock is asserted rather than observed, and
   whether the canonical Permit2 contract interoperates with B20 `transferFrom` is untested.
   Every mechanism above needs a testnet pass before anyone ships it.

2. **Smart accounts remain excluded, and that is B20's ceiling, not this scheme's.**
   `IB20.sol:584-585` limits permit to EOA ECDSA, no ERC-1271. This scheme restores gasless
   settlement for EOAs only. By our own ledger measurements on Base (trailing 30 days), ERC-4337
   bundlers carry 5.6% of x402 transactions and 11.3% of volume, and roughly half of the top ~400
   sender addresses are bundlers, so smart accounts are not a corner case and their share is
   growing. The
   candidate answers are ERC-7710 delegation taught to call `transferFromWithMemo` (possible
   today, unbuilt), or Base adding ERC-1271 support or a native authorization entry point (3.4).
   Which of these the ecosystem should standardize on is genuinely open.

3. **Per-offer memo vs per-payment memo.** The digest binds the offer, not the payment instance,
   so it is recomputable by third parties from public 402 bytes, at the cost of not
   distinguishing two payments for the same offer by memo alone (they differ by transaction hash
   and authorization nonce). The alternative, folding the authorization nonce into the preimage,
   yields globally unique memos but destroys third-party recomputability and per-offer
   aggregation. A version byte in `extra` could support both. Which default serves the protocol
   better is open.

4. **Method vs scheme.** Is `b20` a fourth `AssetTransferMethod` row in `exact` on EVM, or a
   separate scheme document under `specs/schemes/`? The method table reads as designed for
   exactly this kind of extension, but that call belongs to maintainers.

5. **Proxy governance.** Who deploys `x402B20ExactProxy`, who audits it, and is the CREATE2
   address reserved in the same registry as `x402ExactPermit2Proxy`
   (`0x402085c248EeA27D92E8b30b2C58ed07f9E20001`, `scheme_exact_evm.md`, Annex)? An unaudited
   proxy holding transient allowances is the largest new attack surface this scheme introduces.

6. **Executor policy discovery.** Tokens with a restrictive `TRANSFER_EXECUTOR_POLICY` will
   reject the proxy until their issuer authorizes it. Should the 402 `extra` carry an issuer
   statement, should facilitators probe `policyId` and cache per-token settleability, and is
   there any appetite on the issuer side for a public "x402-settleable" convention? Unknown until
   real issuers exist, which is to say, unknown today.

7. **Refund and partial-settlement conventions.** Section 4 sketches a reverse-transfer
   convention but ordering, partial refunds, and how refunds interact with per-offer memos (a
   refund of which of N same-memo payments?) are unspecified.

8. **`bytes32(0)` and memo-less settlements.** B20 permits a zero memo (`IB20.sol:350`), and a
   plain `transferFrom` settlement with no `Memo` event is still money received. Should verifiers
   accept memo-less settlements as valid-but-unbound, and should the scheme mark the memo
   REQUIRED at the facilitator even though the chain does not require it? This draft says
   REQUIRED, but it is a policy choice, not a technical necessity.

## 7. Status

Draft for discussion, written against the published B20 interfaces on activation day.
