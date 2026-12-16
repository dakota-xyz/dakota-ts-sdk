# Dakota TypeScript SDK - Agent Reference

## Install

```bash
npm install @dakota-xyz/ts-sdk
```

## Quick Start

```typescript
import { DakotaClient, Environment } from '@dakota-xyz/ts-sdk';

const client = new DakotaClient({
  apiKey: process.env.DAKOTA_API_KEY!,
  environment: Environment.Sandbox, // default
});
```

## API Reference

### Customers

```typescript
// Create customer (triggers KYB)
const customer = await client.customers.create({
  name: 'Acme Corp',
  customer_type: 'business',
  external_id: 'your-internal-id', // optional
});
console.log(customer.application_url); // KYB onboarding URL

// Designate as a sub-client at creation (ENG-2454).
// `is_sub_client` can ONLY be set here — a regular customer cannot be
// promoted to a sub-client afterwards. Cannot be combined with
// `sub_client_id`.
const subClient = await client.customers.create({
  name: 'Partner Corp',
  customer_type: 'business',
  is_sub_client: true,
});

// List customers
for await (const customer of client.customers.list()) {
  console.log(customer.name, customer.kyb_status);
}

// List with filters
const active = client.customers.list({ kyb_status: 'active' });

// `status` is the SINGLE client-facing status — one value collapsing the
// frozen state, the application decision, and the application lifecycle.
// The *_statuses filters take a COMMA-SEPARATED STRING, not an array.
const needsAttention = client.customers.list({ status: 'info_requested,frozen' });

// list() iterates rows and drops the envelope, so the per-status counts a
// dashboard header renders come from listPage(). They ignore the `status`
// selection, so every chip keeps its count while one is the active filter.
const page = await client.customers.listPage({ limit: 25, sort_by: 'created_at' });
console.log(page.status_counts?.info_requested ?? 0);

// List sub-clients only
const subClients = client.customers.list({ is_sub_client: true });

// Collect all to array
const all = await client.customers.list().toArray();

// Get single customer
const customer = await client.customers.get('cust_abc123');

// Delete a customer (soft delete; 409 if it still has accounts or is
// referenced as a sub-client)
await client.customers.delete('cust_abc123');

// What rails can this customer use, and what is still blocking each?
// Partner-agnostic: requirements are keyed by an opaque terms id or
// document type, never a provider or partner name.
const { capabilities } = await client.customers.getCapabilities(customerId);
for (const cap of capabilities) {
  if (cap.status !== 'action_required') continue;
  for (const req of cap.requirements) {
    console.log(`${cap.capability}: ${req.title} → ${req.url}`);
  }
}

// Re-engage an APPROVED customer whose onboarding token expired — mints a
// fresh application_url for the hosted terms-acceptance flow.
const { application_url } = await client.customers.reEngage(customerId);

// Withdraw an UNDECIDED onboarding application — e.g. after an RFI the
// customer chose not to answer. FINAL: status becomes 'withdrawn' and
// onboarding again needs a new application. Already decided → 409.
// Emits customer.application.withdrawn.
await client.customers.withdrawApplication(customerId, applicationId, {
  reason: 'Customer opted not to proceed', // optional, ≤500 chars, shown to reviewers
});
```

#### Importing existing customers

Two import paths, and they behave differently. Sumsub redeems synchronously
and returns per-token results in the response. Persona redemption is
asynchronous on Persona's side, so it returns a JOB you poll.

```typescript
// Sumsub — synchronous
const result = await client.customers.bulkImportFromSumsubTokens({
  tokens: ['_act-sbx-jwt-...', '_act-sbx-jwt-...'],
});

// Persona Connect share tokens (cnst_...) — asynchronous, up to 5,000/request
const job = await client.customers.importPersonaTokens({
  tokens: ['cnst_ABC123def456', 'cnst_GHI789jkl012'],
});
console.log(`${job.accepted}/${job.total} queued as ${job.job_id}`);

// `skipped` is about the token STRING (malformed, duplicated in the batch,
// or already imported) — never a compliance decision about a person.
for (const s of job.skipped ?? []) {
  console.warn(`token #${s.index} skipped: ${s.reason}`);
}

// Poll for per-token results. Rows page on a row-index cursor.
let after: number | undefined;
for (;;) {
  const status = await client.customers.getPersonaImportJob(job.job_id!, {
    results_after_index: after,
  });
  for (const row of status.results ?? []) {
    // in flight: queued, inquiry_created, redeem_requested, redeemed, finalizing
    // terminal:  succeeded, failed, expired, stuck, cancelled
    if (row.state === 'succeeded') console.log(row.customer_id, row.application_id);
    if (row.state === 'failed') console.error(row.token, row.error_code, row.error);
    after = row.index;
  }
  if (!status.has_more_results) break;
}

// List past import jobs (own cursor — `starting_after` + `has_more`)
const { jobs, has_more } = await client.customers.listPersonaImportJobs({ limit: 20 });
```

### Recipients

```typescript
// Create recipient under customer
const recipient = await client.recipients.create(customerId, {
  name: 'Treasury Account',
});

// List recipients for customer
for await (const recipient of client.recipients.list(customerId)) {
  console.log(recipient.name);
}

// Get recipient
const recipient = await client.recipients.get(recipientId);

// Update recipient
const updated = await client.recipients.update(recipientId, {
  name: 'Updated Name',
});
```

### Destinations

```typescript
// destinations.create returns just `{ id }` (per IDResponse) — it does
// NOT return the full destination object. Call destinations.list to
// read the rest of the fields if needed.

// Create bank destination (for off-ramp)
const bankDest = await client.destinations.create(recipientId, {
  destination_type: 'fiat_us',
  name: 'Primary Bank Account',
  bank_name: 'Chase Bank',
  account_holder_name: 'Acme Corp',
  account_number: '123456789',
  aba_routing_number: '021000021',
  account_type: 'checking',
});
const bankDestId = bankDest.id;

// Create crypto destination (for on-ramp)
const cryptoDest = await client.destinations.create(recipientId, {
  destination_type: 'crypto',
  name: 'Crypto Wallet',
  crypto_address: '0x742d35Cc6634C0532925a3b844Bc9e7595f...',
  network_id: 'ethereum-mainnet',
});
const cryptoDestId = cryptoDest.id;

// List destinations — these DO have `destination_id` (full union shape)
for await (const dest of client.destinations.list(recipientId)) {
  console.log(dest.destination_id, dest.destination_type);
}
```

### Accounts

```typescript
// Create off-ramp account (crypto → USD)
const offramp = await client.accounts.create({
  account_type: 'offramp',
  customer_id: customerId,
  fiat_destination_id: bankDestId,
  asset: 'USDC',
  network_id: 'ethereum-mainnet',
  rail: 'ach',
  capabilities: ['ach'],
});
// Returns: { crypto_address: '0x...' } - customer sends USDC here

// Create on-ramp account (USD → crypto)
const onramp = await client.accounts.create({
  account_type: 'onramp',
  customer_id: customerId,
  crypto_destination_id: cryptoDestId,
  asset: 'USDC',
  network_id: 'ethereum-mainnet',
  rail: 'ach',
  capabilities: ['ach'],
});
// Returns: { bank_account: { bank_name, aba_routing_number, account_number } } - customer sends USD here

// Create swap account (crypto → crypto)
const swap = await client.accounts.create({
  account_type: 'swap',
  customer_id: customerId,
  crypto_destination_id: cryptoDestId,
  asset: 'USDC',
  network_id: 'ethereum-mainnet',
  destination_asset: 'USDT',
  destination_network_id: 'polygon-mainnet',
});

// List accounts
const accounts = await client.accounts.list({ customer_id: customerId }).toArray();

// Get account
const account = await client.accounts.get(accountId);

// Update the developer fee (the only updatable field). Setting one kind
// replaces the other: basis points, or a fixed fee as a decimal STRING in
// units of the deposited asset (at most 2 decimals, > 0).
const updated = await client.accounts.update(accountId, {
  account_type: 'onramp',
  developer_fee_fixed: '10.00',
});
// Fixed-fee accounts report the smallest deposit that will be converted
console.log(updated.developer_fee_fixed, updated.minimum_deposit); // '10.00', '10.01'
```

### Transactions

```typescript
// Create one-off transaction
const tx = await client.transactions.create({
  customer_id: customerId,
  amount: '1000.00',
  source_asset: 'USDC',
  source_network_id: 'ethereum-mainnet',
  destination_id: destinationId,
  destination_asset: 'USD',
  destination_payment_rail: 'ach',
  payment_reference: 'Invoice #12345', // optional
});
console.log(tx.crypto_address); // Send USDC here
console.log(tx.status);

// List transactions. GET /transactions serves THREE resource families from
// one path, and the family decides the row shape:
//   omitted / 'one_off'  -> OneOffTransaction   (the default)
//   'wallet'             -> WalletTransaction
//   'auto_account'       -> AutoTransaction     (requires customer_id)
// The SDK always names the family on the wire, so the iterator's element type
// is the family you asked for. Left to the server it is INFERRED from the
// other filters, and customer_id alone infers auto_account.
for await (const tx of client.transactions.list()) {
  console.log(tx.id, tx.status, tx.amount);
}

// This customer's ONE-OFF transactions
const completed = client.transactions.list({
  customer_id: customerId,
  status: 'completed',
});

// This customer's AUTO-ACCOUNT transactions — different family, different shape
const autoRows = client.transactions.list({
  transaction_type: 'auto_account',
  customer_id: customerId,
});

// Wallet-scoped filters (ENG-2368). Require transaction_type: 'wallet'.
//  - wallet_id — filter to one wallet
//  - direction — 'out' = sent FROM the wallet, 'in' = received TO it
const sentFromWallet = client.transactions.list({
  transaction_type: 'wallet',
  wallet_id: walletId,
  direction: 'out',
});

// Get transaction
const tx = await client.transactions.get(transactionId);

// Cancel transaction (only pending)
const cancelled = await client.transactions.cancel(transactionId);
```

### Auto Transactions

```typescript
// List auto transactions
for await (const tx of client.autoTransactions.list()) {
  console.log(tx);
}

// Get auto transaction
const tx = await client.autoTransactions.get(autoTransactionId);
```

### Wallets

```typescript
// Create wallet
const wallet = await client.wallets.create({
  customer_id: customerId,
  family: 'evm',
  name: 'Treasury Wallet',
});
console.log(wallet.address);

// Get a single wallet
const wallet = await client.wallets.get(walletId);

// Get balances — returns the full WalletBalances envelope from the
// platform: { wallet_id, address, balances, total_amount_usd }.
const { address, total_amount_usd, balances } =
  await client.wallets.getBalances(walletId);
console.log(`${address} → $${total_amount_usd}`);
for (const b of balances) {
  console.log(b.asset.id, b.amount_usd);
}

// Get policies attached to a wallet
const attachedPolicies = await client.wallets.getPolicies(walletId);
for (const policy of attachedPolicies) {
  console.log(policy.id, policy.name);
}

// Send a transaction from a wallet — requires an EndorsedRequest
// envelope (`{ signatures, intent }`). Build the SendTransactionIntent,
// canonicalize per RFC 8785, sign with the wallet's signer-group ECDSA
// P-256 key, base64-encode the DER signature, then post the envelope.
import { canonicalJSON } from '@dakota-xyz/ts-sdk';
import { createSign, createPrivateKey, randomUUID } from 'node:crypto';

const intent = {
  wallet_id: walletId,
  caip2: 'eip155:1',                 // 11155111 for sepolia
  operation: {
    kind: 'transfer',
    from: wallet.address,
    to: '0x...',
    amount: '100', // shortest decimal form: the platform re-serializes the amount before it verifies the signature
    asset_id: 'USDC',
  },
  idempotency_key: randomUUID(),
};
const canonical = canonicalJSON(intent);
const sig = createSign('SHA256').update(canonical).sign({
  key: createPrivateKey({ key: privateKeyDer, format: 'der', type: 'pkcs8' }),
  dsaEncoding: 'der',
});
const tx = await client.wallets.createTransaction(walletId, {
  signatures: [sig.toString('base64')],
  intent,
});
```

### Events

```typescript
// List events
for await (const event of client.events.list()) {
  console.log(event.type, event.data);
}

// Filter by type
const customerEvents = client.events.list({ event_type: 'customer.created' });

// Get event
const event = await client.events.get(eventId);
```

### Applications (KYB)

```typescript
// List applications
for await (const app of client.applications.list()) {
  console.log(app);
}

// Get application
const app = await client.applications.get(applicationId);

// Submit for review
const submitted = await client.applications.submit(applicationId);

// Add associated individual
const individual = await client.applications.addIndividual(applicationId, {
  first_name: 'John',
  last_name: 'Doe',
  email: 'john@example.com',
  role: 'beneficial_owner',
});

// List individuals
for await (const ind of client.applications.listIndividuals(applicationId)) {
  console.log(ind);
}

// Update business details
await client.applications.updateBusinessDetails(applicationId, {
  business_name: 'Acme Corp',
  // ... other fields
});

// Get document upload URL
const { upload_url, document_id } = await client.applications.getDocumentUploadUrl(
  applicationId,
  { document_type: 'articles_of_incorporation', file_name: 'articles.pdf' }
);
```

### Policies

```typescript
// Create policy
const policy = await client.policies.create({
  name: 'Daily Limit',
  description: 'Limits daily transfers',
});

// List policies
for await (const policy of client.policies.list()) {
  console.log(policy);
}

// Get policy
const policy = await client.policies.get(policyId);

// Delete policy
await client.policies.delete(policyId);

// Add rule
const rule = await client.policies.addRule(policyId, {
  type: 'daily_limit',
  limit: '10000.00',
});

// Attach to wallet (endorsed: sign attachPolicyPayload(walletId, policyId, key,
// { policyVersion: policy.version }) and send the same policy_version in the
// intent; a policy changed since signing throws StalePolicyVersionError)
await client.policies.attachToWallet(policyId, walletId, { endorsement, idempotencyKey: key });

// Detach from wallet (same, with detachPolicyPayload)
await client.policies.detachFromWallet(policyId, walletId, { endorsement, idempotencyKey: key });

// List wallets attached to this policy
const policyWallets = await client.policies.getWallets(policyId);
for (const w of policyWallets) {
  console.log(w.id, w.name, w.family);
}
```

### Signer Groups

```typescript
// Create signer group (governance settings are optional)
const group = await client.signerGroups.create({
  name: 'Approvers',
  member_keys: [adminPublicKey, opsPublicKey], // base64 public keys of existing signers
  governance_threshold: 2,
});

// List signer groups
for await (const group of client.signerGroups.list()) {
  console.log(group.id, group.version, group.effective_governance_threshold);
}

// Add an existing signer's public key (UNSIGNED: a governed group refuses it
// with EndorsementRequiredError; use addSignerSigned below)
await client.signerGroups.addSigner(groupId, { member_key: signerPublicKey });

// Attach to wallet
await client.signerGroups.attachToWallet(walletId, groupId);

// Detach from wallet
await client.signerGroups.detachFromWallet(walletId, groupId);

// List wallets attached to this signer group
const groupWallets = await client.signerGroups.getWallets(groupId);
for (const w of groupWallets) {
  console.log(w.id, w.name, w.family);
}

// Get a group including the signers that were REMOVED from it
const withHistory = await client.signerGroups.get(groupId, { include_removed: true });
for (const s of withHistory.removed_members ?? []) {
  console.log(s.name, 'removed at', s.removed_at);
}

// Remove a signer from a group, unsigned — takes the KSUID `signer_id`, NOT
// the public key (client.signers.delete() is the one that takes a public key).
await client.signerGroups.removeSigner(groupId, signerId);
```

#### Signed (governed) changes

A governed group (client with governance enforcement on, or a group with
governance settings) needs signatures from its governing members for member
adds, removals and governance updates. The SDK reads the group's `version`,
builds the canonical intent, signs it, and sends the same lowercase UUID as
the intent's `idempotency_key` and the `X-Idempotency-Key` header.

```typescript
import { ES256Signer, StaleSignerGroupVersionError } from '@dakota-xyz/ts-sdk';

const admin = ES256Signer.fromPrivateKey(adminPkcs8Pem); // or any { sign(bytes) => base64 DER }
await client.signerGroups.addSignerSigned(groupId, newMemberKey, [admin]);
await client.signerGroups.removeSignersSigned(groupId, [memberKey], [admin, ops], { staleRetries: 1 }); // 0-5; each retry re-signs
// Governance replaces the WHOLE state: a setting left out or null is cleared.
// (No staleRetries here: a re-sign would undo a concurrent change.)
await client.signerGroups.updateGovernanceSigned(groupId, { governance_threshold: 2 }, [admin]);

// Passkey, two phase (server -> browser -> server). The API key never goes to the browser:
const change = await client.signerGroups.prepareAddSigner(groupId, newMemberKey); // plain JSON
// browser (import from '@dakota-xyz/ts-sdk/governance', no Node deps):
//   const cred = await navigator.credentials.get({ publicKey: { challenge: buildChallenge(change.canonical), rpId } });
//   const sig = packAssertion(cred);
await client.signerGroups.submitSignedChange(change, [sig]);

// Low level (you signed the body yourself; options.idempotencyKey is REQUIRED and must equal the intent's key)
await client.signerGroups.removeSigners(groupId, { members_to_remove, signer_group_version, signatures }, { idempotencyKey });
await client.signerGroups.updateGovernance(groupId, { governance_threshold, signer_group_version, signatures }, { idempotencyKey });
```

Intent builders (pure, also in `@dakota-xyz/ts-sdk/governance`):
`addSignersToGroupIntent`, `removeSignersFromGroupIntent`,
`updateSignerGroupGovernanceIntent`, `createCryptoDestinationIntent` — each
returns `{ intent, canonical, bytes }`. ES256 signs SHA-256 of `bytes` (DER,
base64); a passkey's WebAuthn `challenge` is `bytes` itself (`buildChallenge`),
and its `signatures[]` entry is `packAssertion(credential)`.

Errors (subclasses of `APIError`): `EndorsementRequiredError` (400, unsigned),
`InsufficientEndorsementsError` (403, `have`/`need`),
`StaleSignerGroupVersionError` (409, re-read version and re-sign),
`StalePolicyVersionError` (409 on a policy attach/detach signed with `policyVersion`: re-read the policy and re-sign),
`BelowThresholdError` (422), `InvalidGoverningGroupError` (409).

### Signers

```typescript
// List all signers
for await (const signer of client.signers.list()) {
  console.log(signer.public_key);
}

// Get signer by public key
const signer = await client.signers.getByPublicKey(publicKey);

// Delete signer by public key
await client.signers.delete(publicKey);
```

### API Keys

```typescript
// Create an API key with a name and a scope: 'full_access', 'operate' or
// 'read_only'. A key created without a scope has full access.
const { id, key } = await client.apiKeys.create({
  name: 'prod-payouts',
  scope: 'operate',
});
// key is only shown once!

// List API keys
for await (const apiKey of client.apiKeys.list()) {
  console.log(apiKey.name, apiKey.scope, apiKey.last_used_at);
}

// Rename a key, change its scope, or both. A new scope applies from the
// next request made with the key.
await client.apiKeys.update(id, { scope: 'read_only' });

// Delete API key
await client.apiKeys.delete(id);
```

A key can do what its scope allows. It does not take the role of the person
who created it, and it keeps working after that person is removed.

### Users

```typescript
// Create user
const user = await client.users.create({
  email: 'user@example.com',
  role: 'admin',
});

// List users
for await (const user of client.users.list()) {
  console.log(user.email);
}

// Get user
const user = await client.users.get(userId);

// Update user
const updated = await client.users.update(userId, { role: 'viewer' });

// Delete user
await client.users.delete(userId);
```

### Webhooks

```typescript
// Create webhook target
// `event_types` is an exact-match list (no wildcards). With `global: false`
// and no `event_types`, the target receives no events. `global: true`
// receives every event type and ignores `event_types`.
const target = await client.webhooks.createTarget({
  url: 'https://example.com/webhooks',
  global: false,
  event_types: ['customer.created', 'transaction.one_off.updated'],
});

// List targets
for await (const target of client.webhooks.listTargets()) {
  console.log(target.url);
}

// Update target
const updated = await client.webhooks.updateTarget(targetId, {
  global: true,
});

// Delete target
await client.webhooks.deleteTarget(targetId);

// List webhook events
for await (const event of client.webhooks.listEvents()) {
  console.log(event);
}

// Replay event
await client.webhooks.replayEvent(eventId);
```

### Info (Capabilities)

```typescript
// Get supported countries
const countries = await client.info.getCountries();

// Get supported networks
const networks = await client.info.getNetworks();
for (const network of networks) {
  console.log(network.id, network.name);
}
```

### Legal Documents

```typescript
// UNAUTHENTICATED — callable before a customer relationship exists.
// An index without the text; fetch the one you will display.
for (const doc of await client.legal.list()) {
  console.log(doc.key, doc.version, doc.title);
}

const tos = await client.legal.get('dakota_tos');
render(tos.content);

// A revision is IMMUTABLE, so cache (key, version) forever. legal.list() is
// not cacheable — it names whichever revision is in force NOW.
const older = await client.legal.get('dakota_tos', '2026-07-23');

// Record what the customer actually saw, not whichever revision was current
// when the request landed.
await client.applications.submitAttestation(applicationId, {
  attestation_type: 'terms_of_service',
  legal_document_version: tos.version,
  applicant_id: attestorId,
});

// The accept-agreements page context: what is still owed and who may accept
// it. Deliberately NOT the application — applications.get() would return the
// whole KYB record, and the link reaching this endpoint is emailed, so its
// token is scoped to this call and the attestation submission.
const ctx = await client.applications.getLegalAcceptance(applicationId);
// A business may have several control persons; an individual application has
// exactly one permissible attestor, so there is nobody to pick.
const attestor = ctx.application_type === 'individual' ? ctx.attestors[0] : pick(ctx.attestors);
```

### RD Marketing Fee

```typescript
// The client comes from the session — no id to pass. A client with no
// contract gets a 404; an EMPTY list means the contract starts later.
const months = await client.rdMarketingFee.listMonths(); // newest first
const statement = await client.rdMarketingFee.getStatement(months[0]);

for (const day of statement.daily) {
  // ABSENT is not zero: absent means the day is not derived yet, '0' means
  // the client genuinely held no RD. Do not render them alike.
  console.log(day.date, day.balance_minor ?? 'not yet derived');
}

// The running month is included, with its fee figures absent rather than
// zero — the bank's interest posts the month after it is earned.
console.log(statement.owed_minor ?? 'not priced yet');

// Both rates are on the statement: y_bps_annual is the CONTRACT rate the
// Order Form quotes; y_bps_monthly is what THIS month was charged at
// (annual × days_in_month / 365, 2 dp).
console.log(statement.y_bps_annual, statement.y_bps_monthly);

// Where the fee is paid. SEPARATE from client.feePayoutDestination — the two
// programmes pay different assets. RD exists only on Base, so the chain is
// not a parameter. 404 = nothing registered yet (ordinary, not an error);
// 403 = not in the programme. Emits rd_payout_destination.updated.
const dest = await client.rdMarketingFee.setPayoutDestination({
  address: '0x1234567890123456789012345678901234567890',
});
const current = await client.rdMarketingFee.getPayoutDestination(); // chain 'eip155:8453'
```

### Sandbox (Testing)

```typescript
// Simulate an inbound deposit. Fiat rails: ach_inbound, fedwire_inbound,
// swift_inbound, instant_payment_inbound (all take the receiving account_id);
// crypto_inbound takes wallet_address. The rail a deposit books on comes from
// the ACCOUNT, so swift_inbound and fedwire_inbound behave identically.
const result = await client.sandbox.simulateInbound({
  simulation_id: 'sim_' + Date.now(),
  type: 'swift_inbound',
  account_id: accountId,
  amount: '1000.00',
  currency: 'USD',
});

// Simulate KYB approval (requires application_id from customer creation)
const result = await client.sandbox.simulateOnboarding({
  type: 'kyb_approve',        // or 'kyb_reject'. 'applicant_activate' runs the same path as kyb_approve
  applicant_id: applicationId,
  simulation_id: 'sim_' + Date.now(),
});

// Get simulation
const sim = await client.sandbox.getSimulation(simulationId);

// Advance simulation
const advanced = await client.sandbox.advanceSimulation(simulationId);

// List scenarios
for await (const scenario of client.sandbox.listScenarios()) {
  console.log(scenario);
}
```

### Agentic Payments (Beta)

> `x-beta`, flag-gated: endpoints 404 unless enabled for your key. May change without a major-version bump.

```typescript
// Provision a hosted agent and endorse it onto a wallet.
const agent = await client.paymentAgents.create({
  customer_id: customerId,
  name: 'Bill Pay',
  hosted: true,
});
await client.attachUserToWallet(walletId, agent.signer_public_key!, spendingGroupId);
// Inverse (revoke spend permission from the one group you attached):
await client.detachUserFromWallet(walletId, agent.signer_public_key!, spendingGroupId);
// Both accept { idempotencyKey } as a final options arg for durable retries.

// Draft payments from natural language (stateless multi-turn chat).
// Send `timezone` on EVERY turn (the server is stateless) so "tomorrow" and
// "10 am" resolve in the customer's local time rather than UTC.
//
// Turns default to a 180s deadline, not the client's ordinary 15s: a turn is
// a sequence of model calls, so a multi-payee request runs minutes. Pass
// `{ timeout }` for longer turns — and note that an explicit client-wide
// `timeout` WINS over this default, so a client built with a short global
// timeout must raise it here or turns will be cut off.
const conv = client.newAgentConversation(agent.id!, {
  timezone: 'America/Los_Angeles',
});

// A multi-payee turn legitimately runs minutes. Poll for a progress line to
// show under the spinner — advisory display ONLY, never gate behaviour on it.
const poll = setInterval(async () => {
  const p = await client.paymentAgents.getProposalsProgress(agent.id!);
  if (p.active) console.log(`${p.phase}: ${p.detail}`);
}, 3000);

const turn = await conv
  .send('Pay Alice 100 USDC on base-mainnet every month')
  .finally(() => clearInterval(poll));

// BLOCKERS are for your APPLICATION; `reply` is for the customer. They
// ACCOMPANY proposals rather than replacing them — the common case is a
// payee who does not exist yet, where the turn proposes creating them AND
// reports that the limit will not reach them. You have to do both, in that
// order: accept the proposal so the payee gets an id, then amend the limit.
for (const b of turn.blockers) {
  switch (b.code) {
    case 'mandate_does_not_cover_payee':
      // Actionable: amend the limit to ADD b.payee_name as a target. That
      // changes nothing else, so it can never raise the limit.
      openLimitEditor(b.mandate_id, b.payee_name);
      break;
    case 'no_mandate':
      // Nothing to amend — the customer must establish a limit first.
      openLimitCreation();
      break;
    default:
      break; // Ignore codes you don't know; new ones are added over time.
  }
}
if (turn.hasProposals) {
  // Accept proposals -> persisted instructions (+ drafted mandates to sign).
  const result = await client.instructions.create({
    payment_agent_id: agent.id!,
    proposals: turn.proposals,
  });

  // Sign + approve each drafted mandate (§8). The SDK never holds keys.
  const signer = P256MandateSigner.generate(); // HSM/KMS in production
  for (const mandate of result.mandates ?? []) {
    await client.mandates.approve(mandate.id!, {
      approver_public_key: signer.publicKeyBase64(),
      signature: signer.sign(mandateSignPayload(mandate, 'approve')),
    });
  }
}

// Inspect schedules; cancel one.
for await (const sp of client.scheduledPayments.list({ customer_id: customerId })) {
  console.log(sp.status, sp.amount, sp.asset);
  // Audit stamp: mandate_id alone no longer identifies the caps the payment
  // was judged against — a mandate's rule can be amended — so mandate_version
  // rides along. Resolve it via mandates.listVersions().
  console.log(sp.mandate_id, sp.mandate_version);
}

// BEFORE scheduling: how much of the standing limit is actually left?
// Without this, an over-budget payment is only discovered when the gate
// denies it at its due date — days later, with the payee unpaid.
const budget = await client.mandates.getBudget(mandateId);
for (const line of [...budget.per_target, ...budget.aggregate]) {
  // ABSENT remaining_* means "not capped", never "nothing left" — EXCEPT on a
  // per_target line with prior_scope: true. Its spend was booked under an
  // EARLIER target scope (before a target_type amendment) and no current
  // target claims it, so absent remaining_* there means NO headroom.
  // remaining_amount === '?' means the figure could not be summed and MUST
  // be treated as NO headroom — the gate fails closed on the same data.
  const headroom = line.prior_scope ? 'none (prior scope)' : (line.remaining_amount ?? 'uncapped');
  console.log(line.target || '(all payees)', line.bucket, headroom);
}

// Amend a mandate: append a NEW signed version WITHOUT resetting the spend
// already made in the current window. Usage accrues to the MANDATE, so an
// agent that has spent 9,000 of a 10,000 monthly cap and is amended to
// 20,000 has 11,000 left — not 20,000. (Cancel-then-create silently gave a
// fresh budget; this is why amend exists.)
//
// The rule is stored and verified VERBATIM — the endpoint never normalizes
// it. It must already be canonical: `window` present (send 'NONE' for a
// lifetime window), `targets` as recipient ids, `asset` uppercase. And
// target_type/window/asset/network_id must match the current version — only
// the amount fields and targets may differ.
const m = await client.mandates.get(mandateId);
const nextVersion = (m.version ?? 1) + 1;
const newRule = { ...m.rule!, max_amount_in_window: '20000' };
await client.mandates.amend(mandateId, {
  signer_public_key: signer.publicKeyBase64(),
  // Commits to the VERSION, so a v2 signature can never be replayed as v3.
  signature: signer.sign(mandateAmendSignPayload(m, nextVersion, newRule)),
  rule: newRule,
});

// Append-only version history — what makes a payment's mandate_version legible.
for (const v of await client.mandates.listVersions(mandateId)) {
  console.log(v.version, v.approved_by_signer_id, v.rule?.max_amount_in_window);
}

// Register the vocabulary the agent speaks for YOUR product — once, and ONLY
// this way. Without it the agent narrates in platform nouns ("destination",
// "mandate"). A policy sent in a request body is ignored by the platform, so
// there is no per-conversation option to reach for.
await client.agenticPolicy.set({
  payee_model: 'flat', // one entry per payout method, not one payee with N methods
  payout_assets: ['USDC', 'USDT'], // what a PAYEE may receive — state it when
  // your funding asset is never a payout
  labels: { limit: 'spending limit', payee: 'recipient', limit_unit: 'USD' },
  payout_route: 'conversion_account_only', // every payment funds a conversion account
  mandate_strategy: 'external_only', // limits live in YOUR editor; the agent never drafts one
});
// Full replace, not a merge — `{}` clears the registration. Validation is
// strict, so an unknown key or an unimplemented label concept is a 400 HERE
// rather than a surprise on a customer's first conversation.

// Declare your developer fee PER PAYOUT TYPE. The two rates are independent —
// omit one and that payout type carries no fee. Each is EITHER
// `developer_fee_bps` OR a flat `developer_fee_fixed` per payment (a decimal
// string in the deposited asset, e.g. `{ developer_fee_fixed: '10.00' }`),
// never both. A fixed fee is added on top: a 100.00 USDC payment with a
// 10.00 fee leaves the wallet as 110.00, the payee gets exactly 100.00, and
// the spending limit applies to the 110.00.
//
// Declare it in BOTH places, not one or the other. The drafting turn is what
// lets the agent MENTION the fee; the accept is what CHARGES it. Set it only
// on the accept and the customer approves a summary that never disclosed a
// fee and is then charged it.
const priced = client.newAgentConversation(agent.id!, {
  developerFeeDefaults: {
    swap: { developer_fee_bps: 50 },
    offramp: { developer_fee_bps: 25 },
  },
});

await client.instructions.create({
  payment_agent_id: agent.id!,
  proposals: turn.proposals,
  developer_fee_defaults: {
    swap: { developer_fee_bps: 50 },
    offramp: { developer_fee_bps: 25 },
  },
});

// Read-only account insights.
const report = await client.insights.get(customerId);

// The client-level companion: ONE report over the whole book. Items reuse the
// customer report's shape plus `customer_id` (omitted on cross-customer
// aggregates) and `responsibility` ('payment_ops' | 'compliance' — a grouping
// label for routing, NOT ownership). Adds KPI `snapshot.metrics` with
// previous-window values, daily `series` (open-set keys: 'failed_payments',
// 'executed_volume.USDC', …), `facets` (values present BEFORE item filters),
// and a per-customer roll-up in `customers`, sorted worst-first. Filters only
// narrow; the shape never changes. Multi-value filters are comma-separated
// strings. Scans ≤100 customers per request — check
// snapshot.customers.scanned < total. 404 = agentic off, or unknown customer_id.
const portfolio = await client.insights.getClientReport({
  severity: 'critical,warn',
  window_days: 30, // 1–90, default 14
});
for (const row of portfolio.customers) {
  if (row.item_counts.critical > 0) console.log(row.customer_id, row.name);
}
```

Failures of scheduled payments surface as the `scheduled_payment.failed` webhook (`ScheduledPaymentFailedData`); successful fires emit the standard `wallet.transaction.created`.

## Webhook Handling

```typescript
import {
  WebhookHandler,
  WebhookEventType,
  type CustomerRfiRequestedData,
} from '@dakota-xyz/ts-sdk/webhook';

// Trusted Dakota public keys, comma-separated hex. List two (current, new)
// while Dakota rotates its signing key; remove the old one when it retires.
const handler = new WebhookHandler({
  publicKeys: process.env.DAKOTA_WEBHOOK_PUBLIC_KEYS!,
  timestampTolerance: 300, // 5 minutes (default)
});

// Register handlers
handler.on(WebhookEventType.CustomerCreated, async (event) => {
  console.log('Customer created:', event.data.object);
});

handler.on('transaction.*', async (event) => {
  console.log('Transaction event:', event.type, event.data.object);
});

// Onboarding RFI lifecycle. The requested payload lists what is still owed
// (documents by type or purpose, fields, questions) but NEVER the resubmission
// link — it embeds a credential. Read the link from the customer resource.
handler.on<CustomerRfiRequestedData>(WebhookEventType.CustomerRfiRequested, async (event) => {
  const { customer_id, message_id, requirements } = event.data.object;
  // message_id: dedupe redeliveries, pair with the later customer.rfi.responded.
});
handler.on(WebhookEventType.CustomerRfiResponded, async (event) => { /* stop chasing */ });
handler.on(WebhookEventType.CustomerApplicationWithdrawn, async (event) => { /* terminal */ });

handler.onDefault(async (event) => {
  console.log('Unhandled event:', event.type);
});

// Express middleware
import express from 'express';
const app = express();

app.post(
  '/webhooks/dakota',
  express.raw({ type: 'application/json' }),
  handler.expressMiddleware()
);

// Or manual handling
app.post('/webhooks', async (req, res) => {
  try {
    const event = await handler.handleRequest(req.body, req.headers);
    res.status(200).send('OK');
  } catch (error) {
    res.status(400).send(error.message);
  }
});
```

Verification rules (match docs.dakota.xyz "Verifying a Delivery"):
- Prefers `X-Dakota-Webhook-Signatures` (`<8-hex key id>:<base64 sig>` entries,
  comma-separated): unknown key ids are skipped, each trusted key is checked at
  most once, and any trusted entry that verifies accepts the delivery.
- Falls back to `X-Webhook-Signature` (checked against every trusted key) ONLY
  when the list header is missing or blank. A present list header that fails
  is rejected.
- `publicKey` (one key) still works but breaks at a key cutover. A malformed
  key in `publicKeys` throws in the constructor; a malformed legacy
  `publicKey` fails each request instead (as before). Once `publicKeys` has a
  key, `publicKey` is ignored (one warning, key id only, unless it is listed
  in `publicKeys`), so removing a retired key always stops trusting it.
- Without the handler: `verifyWebhookSignatures(rawBody, { timestamp,
  signatures, signature }, publicKeys)`; `keyId(hex)` and `handler.keyIds()`
  give the 8-hex ids, safe to log.

## Error Handling

```typescript
import { DakotaClient, APIError, TransportError } from '@dakota-xyz/ts-sdk';

try {
  await client.customers.get('invalid');
} catch (error) {
  if (error instanceof APIError) {
    console.log('Status:', error.statusCode);
    console.log('Code:', error.code);
    console.log('Message:', error.message);
    console.log('Request ID:', error.requestId);
    console.log('Retryable:', error.retryable);
    console.log('Details:', error.details);
    // For a HUMAN surface: `message` names request fields so a machine caller
    // can self-correct; `userMessage` says it without API vocabulary.
    console.log('Show a person:', error.userMessage ?? error.message);
    // A link that CLEARS the problem, when one exists (today:
    // terms-not-accepted). Token-gated and usable as-is.
    console.log('Resolution:', error.resolutionUrl);
  }
  if (error instanceof TransportError) {
    console.log('Transport error:', error.message);
    console.log('Cause:', error.cause);
  }
}
```

## Environments

| Environment | URL | Use Case |
|-------------|-----|----------|
| Sandbox (default) | `https://api.platform.sandbox.dakota.xyz` | Testing |
| Production | `https://api.platform.dakota.xyz` | Live transactions |

## Networks

| Network | Production ID | Sandbox ID |
|---------|---------------|------------|
| Ethereum | `ethereum-mainnet` | `ethereum-sepolia` |
| Polygon | `polygon-mainnet` | `polygon-amoy` |
| Arbitrum | `arbitrum-mainnet` | `arbitrum-sepolia` |
| Base | `base-mainnet` | `base-sepolia` |
| Optimism | `optimism-mainnet` | - |
| Solana | `solana-mainnet` | `solana-devnet` |

## Retryable Status Codes

| Code | Meaning | Retryable |
|------|---------|-----------|
| 429 | Rate Limited | Yes |
| 500 | Internal Error | Yes |
| 502 | Bad Gateway | Yes |
| 503 | Service Unavailable | Yes |
| 504 | Gateway Timeout | Yes |
| 400 | Bad Request | No |
| 401 | Unauthorized | No |
| 403 | Forbidden | No |
| 404 | Not Found | No |

## Transaction Tracking Patterns

When a user sends crypto to a Dakota off-ramp address, Dakota detects the deposit and creates a transaction. There are two ways to track transactions:

### Pattern 1: Webhooks (Recommended)

Dakota sends webhooks when transactions are created/updated. Set up a webhook endpoint:

```typescript
import { WebhookHandler } from '@dakota-xyz/ts-sdk/webhook';

const handler = new WebhookHandler({
  publicKey: process.env.DAKOTA_WEBHOOK_PUBLIC_KEY!,
});

// Transaction created (deposit detected)
handler.on('auto_transaction.created', async (event) => {
  const tx = event.data.object;
  await db.transactions.create({
    dakota_tx_id: tx.id,
    account_id: tx.account_id,
    amount: tx.source_amount,
    status: tx.status, // 'pending'
  });
});

// Transaction updated (status changed)
handler.on('auto_transaction.updated', async (event) => {
  const tx = event.data.object;
  await db.transactions.update({
    where: { dakota_tx_id: tx.id },
    data: { status: tx.status }, // 'processing' -> 'completed'
  });
});

// Express endpoint
app.post('/webhooks/dakota', express.raw({ type: 'application/json' }), handler.expressMiddleware());
```

Register your webhook URL with Dakota:

```typescript
await client.webhooks.createTarget({
  url: 'https://your-app.com/webhooks/dakota',
  event_types: ['transaction.auto.updated'],
});
```

### Pattern 2: Polling

Poll the API periodically to check for new/updated transactions:

```typescript
async function syncTransactions(accountId: string) {
  const txs = await client.transactions.list({ account_id: accountId }).toArray();

  for (const tx of txs) {
    await db.transactions.upsert({
      where: { dakota_tx_id: tx.id },
      create: {
        dakota_tx_id: tx.id,
        account_id: tx.account_id,
        amount: tx.amount,
        status: tx.status,
      },
      update: { status: tx.status },
    });
  }
}

// Poll every 30 seconds
setInterval(() => syncTransactions('acc_xxx'), 30000);
```

### Transaction Status Flow

```
pending → processing → completed
                    → failed
```

| Status | Meaning |
|--------|---------|
| `pending` | Deposit detected, awaiting confirmation |
| `processing` | Converting crypto → fiat, initiating bank transfer |
| `completed` | Funds sent to bank account |
| `failed` | Transaction failed |

### Environment Differences

| Environment | How Deposits Work |
|-------------|-------------------|
| **Production** | Dakota monitors blockchain, detects deposits in 2-10 minutes |
| **Sandbox** | No blockchain monitoring. Use simulation API (see below) |

### Sandbox: Simulating Transactions

Sandbox custody is real on testnets: Dakota sees real testnet crypto sent to a sandbox address. The banking layer is mocked, so use the simulation API for fiat events:

```typescript
// For on-ramp accounts (USD → crypto): simulate ACH deposit
await client.sandbox.simulateInbound({
  type: 'ach_inbound',
  account_id: onrampAccountId,
  amount: '1000.00',
  simulation_id: `sim_${Date.now()}`,
});

// For one-off transactions: simulate settlement / return / reversal.
// Outbound and reversal types take the funding OFFRAMP account_id AND the
// one_off_transaction_id. (`movement_id` is a deprecated alias.)
await client.sandbox.simulateInbound({
  type: 'ach_outbound_settled', // or fedwire_*, swift_* outbound / reversal
  account_id: offrampAccountId,
  one_off_transaction_id: transactionId,
  amount: '100.00',
  currency: 'USD',
  simulation_id: `sim_${Date.now()}`,
});
```

**Note:** Off-ramp account crypto deposit simulation is not yet available. Use one-off transactions for testing off-ramp flows in sandbox.
