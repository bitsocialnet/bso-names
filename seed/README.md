# Seed list

The names the `.bso` registry registered at launch, the rules they were chosen by, and the script
that builds them. The rules were part of [BSIP-13](https://bsips.bitsocial.net/bsip-13) until the
registry was deployed; they describe a one-time event, so they live here with the list they
produced. The contract side (`seed`, `seedBatch`, `SEED_ROOT`, `SEED_COUNT`, `SEED_END`) stays
specified in BSIP-13.

| File | What it is |
| --- | --- |
| `build-seed-list.mjs` | Builds the seed list at snapshot block `S`. |
| `ens-v2.mjs` | The builder's ENSv2 reader, with its tests in `ens-v2.test.mjs` and `ens-v2.fork.test.mjs` ([Tests](#tests)). |
| `reserved.json` | Reserved names (rule 3). The builder fails if it differs from the table under [Rules](#rules). |
| `supplied-names.json` | Supplied names: `lists`, from the maintainers' community lists, and `owners`, names that owners sent in. |
| `collect-list-names.mjs` | Refreshes `lists` from a checkout of [bitsocialnet/lists](https://github.com/bitsocialnet/lists). |
| `seed-list.json` | Output: the snapshot block, every entry in seeding order (parents first), the candidates not seeded and why, and any event nodes that could not be mapped to a name. |
| `seed-tree.json` | Output once every owner address is known: the OpenZeppelin `StandardMerkleTree` dump. Its root is `SEED_ROOT`, and it gives the proof for every entry. |

## Build and check

```bash
yarn install
RPC_URL=<mainnet RPC> node seed/build-seed-list.mjs --block <S>
RPC_URL=<mainnet RPC> node seed/build-seed-list.mjs --check
```

Without `--block`, `S` is the latest finalized block. `--check` rebuilds at the block recorded in
`seed-list.json` and fails if either output file differs, so anyone can confirm the published list
and root.

The RPC must serve archive state at `S` and `eth_getLogs` with topic filters over the whole chain.
Ranges it refuses are split until it accepts them. On 2026-11-18,
`https://gateway.tenderly.co/public/mainnet` served both, and a build took about 20 seconds. Most other
public endpoints cap log ranges or refuse archive reads.

To refresh the community-list names, run `node seed/collect-list-names.mjs <path to lists>`
on a clean checkout. To add a name an owner sent, add `{ "name": "x.bso" }` to `owners` in
`supplied-names.json` and rebuild.

## Final list

`seed-list.json` and `seed-tree.json` in this directory are the final seed list, at snapshot block
`S` = 26526547 (2026-11-30 07:18:47 UTC).

- It has 138 entries: 94 names in use, 1 ancestor and 43 reserved names. It has no unmapped nodes
  and no candidate that needs manual review.
- `SEED_ROOT` is `0xab167d09136f4ee8dc77c5005235e879e63173d069baf7b48ebdbd8ff3040bee` and
  `SEED_COUNT` is 138.
- The entries, and so the root, are the same as in the preliminary list's last revision: no name
  came into use, changed holder or changed its record between the two blocks.

### Deployment and the comparison at the opening

The registry was deployed with this list on 2026-11-30 at
[`0x85085e9074542F7608D6B54F1151448f0f54b011`](https://etherscan.io/address/0x85085e9074542F7608D6B54F1151448f0f54b011#code).
All 138 entries were seeded in blocks 26527639 to 26527641, and public registration opened at
2026-11-30 11:57:59 UTC.

The [rules](#rules) require the maintainers to compare every seeded record with the name's current ENS
`bitsocial` record at the opening and to publish the names whose records differ.

- Compared at block 26527946 (2026-11-30 11:59:11 UTC), the first minutes after the opening: **no
  seeded record differs** from the ENS record, and no name's ENS holder differs from its seeded
  owner.
- Method: the builder was run at that block (`--block 26527946`) and its entries compared with the
  final list's. It produced the same 138 entries and the same `SEED_ROOT`.
- From the deployment on, the builder reports 94 more `TextChanged` events and lists their nodes as
  unmapped. They are the registry's own events for the seeded `.bso` names, which use ENS's event
  signature. They are not `.eth` names and change no entry.

### Preliminary list and announcement

The [rules](#rules) require the maintainers to publish and announce a preliminary seed list before the final
one, and to leave owners time to supply missing names.

- The preliminary list was built at block 26444681 (2026-11-18). It had no unmapped nodes.
- It was announced on 2026-11-26: <https://x.com/bitsocialnet/status/2125992727858823664>. The
  announcement said the final snapshot would be taken no earlier than 2026-11-29.
- The announced list had 119 entries. On 2026-11-26, after the announcement, 19 reserved names were
  added, which changed no name in use: the list has had 138 entries since.
- No owner supplied a name: `owners` in `supplied-names.json` is empty.

## How names are found

Candidates are every node with a `TextChanged` event for the key `bitsocial`, from any contract, up
to `S`, and every supplied name. An event gives a node, not a name. The builder maps a node through
the supplied names and their ancestors, NameWrapper's `NameWrapped` events, the `NewOwner` and
registrar `Transfer` events in the transaction that set the record, `NewOwner` events under every
known name and under every `.eth` name the node's owner holds, and any event that carries a label's
plaintext with its labelhash as the first indexed topic. A node it cannot map is listed in
`unmappedNodes`, with its labelhash and parent when they are known.

## How names are confirmed at `S`

A candidate must be an ENSIP-15 normalized `.eth` name.

- **ENSv1 names** are read from the ENS registry, BaseRegistrar and NameWrapper. A second-level name
  is registered until 90 days after its expiry. Its holder is its registrant, or the holder of the
  wrapped name. A subname's holder is its registry owner, or the holder of the wrapped name.
- **ENSv2 names**, under a second-level name that was migrated or that ENSv1 does not hold, are
  read by walking the ENSv2 registries from the ETH registry
  `0xf60aba43E1f7F3DAB1186Ff03B561401C9Df85E2`. A name counts as registered while its registry
  reports `REGISTERED`, and its holder is that registry's owner. ENSv2 stops resolving a name at its
  expiry, and its grace period only allows renewal. A second-level name was migrated when the
  migration Graveyard `0xDa021A2C1C2F99574D861Ef8c6fA745851BEB7F6` is its ENSv1 registry owner or
  holds its wrapped name: a locked name stays wrapped when it migrates, so NameWrapper remains its
  registry owner.

The record is read from the name's own resolver with `text`, or with ENSIP-10 `resolve` for a
resolver that answers only that way, with offchain lookups disabled. It is then compared with the
Universal Resolver that BSIP-10 clients use. A name with no resolver of its own, an offchain record,
or a disagreement is not seeded. The last two are marked "needs manual review".

## Tests

The ENSv2 reader is in `ens-v2.mjs`, apart from the builder, so that it can be tested:

```sh
yarn test:seed-builder
```

`ens-v2.test.mjs` uses a stubbed client and runs in CI. `ens-v2.fork.test.mjs` reads the deployed
ENSv2 contracts on a local fork of mainnet and moves the fork's clock past `bitsocial.eth`'s expiry,
to show that `blog.bitsocial.eth` then stops counting as registered although its own registry still
reports it registered. It is skipped unless `ANVIL_RPC_URL` is set:

```sh
anvil --fork-url <mainnet RPC> --port 18547
ANVIL_RPC_URL=http://127.0.0.1:18547 node --test seed/ens-v2.fork.test.mjs
```

## Leaves

Each entry is `[label, parent, owner, record]`, encoded as `["string", "uint256", "address",
"string"]`. `parent` is `0` for a top-level name, and otherwise the decimal `uint256(namehash(p))` of
the parent's `.bso` name. The leaf hash is OpenZeppelin's standard
`keccak256(bytes.concat(keccak256(abi.encode(label, parent, owner, record))))`, which `seed` checks
with `MerkleProof.verify` against `SEED_ROOT`. Seed entries in the order `seed-list.json` lists
them, so that every parent is registered before its subdomains.

## Rules

The parameters the rules refer to:

| Parameter | Value |
| --- | --- |
| Snapshot block `S` | 26526547 (2026-11-30 07:18:47 UTC) |
| Fee recipient | Safe multisig `0x442A54b2AFEe1db441Df5aA825059d663c96AA6E` |

The seed list is a set of entries `(label, parent, owner, record)`, fixed before deployment. `parent`
is `0` for a top-level name, and for a subdomain it is `uint256(namehash(p))`, where `p` is the
subdomain's parent name in `.bso` form.

1. **Names in use.** Every `.eth` name, at any level, that at Ethereum mainnet block `S` resolves in
   ENS (registered and, for a second-level name, not past ENS's grace period) and has a non-empty
   `bitsocial` text
   record. The entry holds the name's first label, its parent, the account that holds the `.eth`
   name at `S` (for a second-level name its registrant or the holder of the wrapped name, for a
   subname its owner in the ENS registry or the holder of the wrapped name), and the value of the
   `bitsocial` record. A second-level name that was migrated to ENSv2, or registered there, and
   every name under it, is read from the ENSv2 registries instead. A second-level name was migrated
   when the ENSv2 migration contract is its owner in the ENSv1 registry or holds its wrapped name (a
   locked name stays wrapped when it is migrated); a second-level name that ENSv1 does not hold is
   read from ENSv2 as well. A name read from ENSv2 is registered while its registry reports it
   registered and every name above it, up to the second-level name, is registered too, and it is
   held by its owner there. ENSv2 stops resolving a name at its expiry, so the grace period applies
   only to ENSv1 names. The record is read on chain from the name's own
   resolver, through `text`, or through ENSIP-10 `resolve` for a resolver that answers only that
   way.
2. **Ancestors.** For every subname under rule 1, each of its ancestors up to the second-level name,
   held by the account that holds that `.eth` name at `S`. An ancestor that has its own `bitsocial`
   record is already listed under rule 1; any other ancestor is listed with an empty record.
3. **Reserved names.** A short list of top-level names that identify the project, its apps, its
   maintainers, and Bitsocial Forge, the company one maintainer runs, with an empty record. A reserved label that is also listed under rule 1 or 2 is
   dropped from the reserved list. A name in use always goes to its current holder.

An entry is left out when the registry could not hold it:

- its label is one the registry rejects, such as a label that starts or ends with `-` (which
  ENSIP-15 allows) or is longer than 255 bytes;
- it is a subname more than `MAX_SUBDOMAIN_DEPTH` = 10 levels below its top-level name, which
  upstream refuses to register; or
- its holder at block `S` is the zero address, to which the registry cannot mint.

Every subname under an entry that is left out is left out too, whatever the reason, because a
subdomain can be seeded only under a registered parent. Their owners keep the `.eth` names. `seed`
applies the same label and depth checks as ordinary registration. The script that builds the list
MUST apply all three checks to every entry and MUST check that every subdomain entry's parent is in
the list, so every entry in the tree can be seeded. The minimum length never excludes an entry: ENS
registers no second-level `.eth` name shorter than 3 characters, and the reserved list has none.

The script takes candidate names from two sources, and MUST confirm each candidate by resolving it
at block `S`:

- **Logs.** It MUST scan Ethereum mainnet logs up to block `S` for both ENS `TextChanged` events,
  `TextChanged(bytes32,string,string)` and `TextChanged(bytes32,string,string,string)`, with the
  indexed key `bitsocial`, emitted by any contract, so that names on custom resolvers and names
  outside every known list are found.
- **Supplied names.** It MUST also check every name on a published list of supplied names: the
  names in the maintainers' community lists, and every name an owner sends the maintainers before
  the seed list is fixed. This covers what the logs cannot give.

A log holds a node, not a name, and a subname's label may never have been published on chain. The
script MUST publish, with the seed list, every event node it could not map to a name. Rules 1 and 2
cover only names the script finds, so these are not seeded:

- a name whose record is served by an offchain
  ([EIP-3668](https://eips.ethereum.org/EIPS/eip-3668)) or wildcard
  ([ENSIP-10](https://docs.ens.domains/ensip/10)) resolver, even when it is supplied, because it
  has no record or owner on chain to copy;
- a name whose onchain resolver returns a `bitsocial` record without emitting `TextChanged`, unless
  it is supplied; and
- a name behind an event node nobody could map, unless it is supplied.

A name that is missed cannot be added once `SEED_ROOT` is deployed. Before the seed list is fixed,
the maintainers MUST therefore publish and announce a preliminary seed list together with the
unmapped nodes, and SHOULD leave owners at least 3 days to supply missing names.

Rules 1 and 2 take only `.eth` names whose labels are already ENS-normalized
([ENSIP-15](https://docs.ens.domains/ensip/15)): normalizing the name leaves it unchanged. ENS
registers unnormalized spellings such as `MEMES.eth` as separate names, but BSIP-10 clients normalize
before resolving, so those names never served a Bitsocial identity. Leaving them out keeps them from
competing with the normalized name for the same `.bso` label. The seed list MUST contain at most one
entry per `(label, parent)`, and the script MUST check this.

Reserved names:

| Labels | Owner |
| --- | --- |
| `bitsocial`, `bitsocialnet`, `bitsocialchain`, `bso`, `bsips`, `pkc`, `pkcprotocol`, `plebbit`, `5chan`, `seedit`, `wetube`, `gitcommons`, `modelswarm`, `infinipedia`, `mintpass`, `agoraswap`, `bitsocialapp`, `bitsocialchat`, `bitsocialforum`, `bitsocialmesh`, `bitsocialnetwork`, `bitsocialtoken`, `bitsocialgraph`, `bitsocialalgorithms`, `bitsocialnames`, `bitbones`, `hopium`, `spamblocker`, `pkcjs`, `bsip` | fee recipient |
| `bitsocialforge`, `forge`, `forgerpc`, `forgeimages`, `forgepass`, `forgegold`, `5archive`, `seeditarchive` | Bitsocial Forge, `0x80F6Bf31441ff217e3aA2811c1f5FF85308e1FC7` |
| `tom`, `tommaso`, `tomcasaburi` | Tommaso Casaburi, `0x89e768DDF3696EB79112734fB0755AB27F8C5620` |
| `rinse`, `rinse12` | Rinse, `0x98BDDCd3282F95A6553373Dab10b5AEfE0128117` |
| `esteban`, `estebanabaroa` | fee recipient |

Why these names: squatters can use project and maintainer names to impersonate them. The list is
limited to names the project, its maintainers, and Bitsocial Forge already use. It reserves no word
for its own sake: every label, even a common word such as `forge` or `tom`, is a name one of them
already uses. Names in use take precedence over it.

`SEED_ROOT` is the root of an OpenZeppelin `StandardMerkleTree` over the entries, with leaf encoding
`["string", "uint256", "address", "string"]` for `(label, parent, owner, record)`. Before
deployment, the seed list, the reserved list, and the script that builds them from block `S` MUST be
published in this directory, so anyone can rebuild `SEED_ROOT` and check every entry. Block `S` SHOULD be as close to deployment as practical.

### Maintainers' duties

The maintainers MUST seed every entry before `SEED_END`, SHOULD do so within one hour of deployment,
and MUST publish a check that every entry is registered to its listed owner. An entry that is still
unseeded at `SEED_END` loses its protection: a top-level label opens to public registration, and a
subdomain is left to its parent's owner.

Because `commit` is not paused, anyone can commit before the opening and reveal as soon as it comes.
A commitment is valid at the opening only if it was made at least 60 seconds and at most 24 hours
before it. The maintainers MUST announce the planned deployment time in advance, and the
announcement MUST state these limits.

At the opening the maintainers MUST compare every seeded record with the name's current ENS
`bitsocial` record and publish the names whose records differ, so that their owners can update the
`.bso` record. They SHOULD repeat the comparison 30 and 90 days later. It is the only notice such an
owner gets.
