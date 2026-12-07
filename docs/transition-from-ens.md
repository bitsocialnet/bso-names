# The move of `.bso` from ENS

Before this registry was deployed on 2026-11-30, a `.bso` name was an alias of an ENS name: clients
resolved `memes.bso` by reading the `bitsocial` text record of `memes.eth`. BSIP-13 described the
move from that arrangement to this registry. Clients now resolve `.bso` names from the registry
alone, so that text was removed from the BSIPs. It is kept here as the record of why the registry
was launched the way it was. The passages below are quoted from BSIP-13 as it stood before the
removal; links to other sections of the BSIP were left as written and do not resolve here.

How the seeded names were chosen is in [`seed/README.md`](../seed/README.md).

## From the Abstract

At launch, every `.bso` name in use through ENS at a snapshot block, subdomains
included, is copied into the registry with the same owner and record, as long as the registry
accepts its label and its entry is seeded before public registration opens. Anyone can seed an
entry, and the maintainers must seed them all. Names that come into use later are not copied.

## From the Motivation

The legacy resolver looked up `memes.bso` as `memes.eth`
([BSIP-10](./bsip-10.md#resolving-bso-and-eth-names)). This tied every `.bso` name to an ENS name
bought at ENS prices and on ENS terms. In October 2026 a maintainer was quoted more than $20 for
three years for a new community name under ENS v2. Most owners will not pay that to try out a
community, so they run key-only communities, which are harder to find and cannot recover from a key
compromise ([BSIP-10](./bsip-10.md#key-migration)).

## From Resolving `.bso` names

On activation this BSIP no longer defines `.eth` resolution. `.eth` is then a TLD like any other
under BSIP-10's [Resolver interface](./bsip-10.md#resolver-interface): a client that has no resolver
for it gets the outcome **unsupported** for a `.eth` name, and a client MAY still support `.eth`
with a resolver of its own, in which case its names match only exactly. ENS remains the source of
the seed list and nothing more.

Each client activates when it ships a resolver that implements this section. Clients SHOULD NOT
activate before the opening. An activated client resolves `.bso` names from the registry alone and
does not consult ENS for them.

## From Name equivalence

[BSIP-10's exact name comparison](./bsip-10.md#name-equivalence) applies to `.bso` names. `bot.bso`
and `bot.eth` can have different owners and different records. A publication can match a named
identity-list entry only by carrying that exact name and verifying it with a configured resolver.

When a named community changes its name from `a.eth` to `a.bso`, a stored comment whose signed
`communityName` is `a.eth` no longer belongs to the renamed community. This follows the same
[community membership rule](./bsip-10.md#community-membership-of-comments) as any other rename.
The comment's timestamp and community key do not change the result of the name comparison.

## From the Rationale, the first bullet before it was shortened

- **An interim registry instead of ENS.** ENS prices and payment terms are set by ENS. Waiting for
  Bitsocial Chain would leave `.bso` tied to them for an unknown time.

- **Seed from a snapshot instead of checking ENS on chain.** The registry could let `.eth` holders
  claim matching `.bso` names by reading ENS during a claim window. That would tie an immutable
  contract to ENS contracts, which have changed before, and give `.bso` names to every `.eth` holder,
  squatters included. Seeding only names that have a `bitsocial` record, at any level, copies exactly
  the identities Bitsocial users rely on, records included, so a community that already signs its
  record as `x.bso` keeps resolving for the first year without its owner doing anything. One that
  signs as `x.eth` has to publish again under the `.bso` spelling
  ([Backwards Compatibility](#backwards-compatibility)). Renewal is permissionless, so anyone can
  extend a seeded name for its owner. Subnames bring their ancestors so that the registry can hold
  them. The cost is that the maintainers build the list. Fixing it at block `S` and publishing the
  script makes it checkable.

- **No transition window.** The seed list freezes records at block `S`, and under BSIP-10 a changed
  record moves a community to another key. An earlier draft made activated clients also resolve
  `x.eth` for 90 days and treat a disagreement as **unknown**. That costs an extra lookup per name,
  and it lets whoever holds `x.eth` make `x.bso` **unknown** by setting a different record. For a
  `.bso` name registered after the opening, that is anyone willing to register the `.eth` name. On a
  seed list of about 100 names, a stale record that its owner can fix at once is the smaller
  problem, and the published comparison tells the owner about it.

- **Use the registry for `.bso`.** The two registries can have different owners for the same label.
  Separate resolution lets `.bso` work without ENS after activation, and clients can still add a
  separate ENS resolver. Authors and communities that sign as `x.eth` need to use a `.bso` name to be
  named in clients without an ENS resolver. See [Backwards Compatibility](#backwards-compatibility).

- **Exact names for stored comments.** A historical exception was considered for comments that carry
  the community's identity key and a timestamp before `SEED_END`. In the
  [public-directory crawl](https://github.com/pkcprotocol/pkc-js/pull/640), all 720 comments signed
  for the old `.eth` spelling lacked `communityPublicKey`, so the exception would have preserved none
  of them. Authors set their own timestamps, which cannot establish that they signed before the
  cutoff. Exact matching treats the change to `.bso` like any other rename.

## The Backwards Compatibility section

- Every `.bso` name in use at block `S`, subdomains included, keeps its owner, key, and record in the
  registry once its entry is seeded, unless the registry rejects its label or depth, its holder
  is the zero address, or the list builder cannot find it: an offchain or wildcard record, or a
  name with no `TextChanged` event or no recoverable label that nobody supplied
  ([Seed list](#seed-list)). The maintainers must seed every entry before `SEED_END`, and an entry
  still unseeded then loses that guarantee ([Seeding](#seeding)).
- A name that comes into use on ENS after block `S` is not seeded. Its owner has to register the
  `.bso` name like anyone else, and someone else may get it first
  ([Security Considerations](#security-considerations)).
- Clients that have not activated keep resolving `x.bso` as `x.eth`, and activated clients read only
  the registry. For a seeded name both registries give the same answer until an owner changes one
  of them. Owners SHOULD keep both records the same while clients that have not activated are in
  use, and clients SHOULD activate promptly.
- A `.bso` name that is not seeded stops resolving in activated clients until someone registers it in
  the registry.
- An activated client that has no resolver of its own for `.eth` no longer resolves `.eth` names
  ([Resolving `.bso` names](#resolving-bso-names)). In such a client:
  - A community cannot be loaded by a `.eth` name.
  - A community whose signed record names it `x.eth` is rejected when it is loaded as `x.bso`,
    because the two are now different names and BSIP-10 requires the record's name to be the name
    that was loaded ([Verifying a community name](./bsip-10.md#verifying-a-community-name)). The
    owner of the seeded or registered `x.bso` must publish a community record with that name.
  - A new publication whose `author.name` ends in `.eth` is rejected by a community node that
    verifies author names, because the outcome is **unknown**
    ([Verifying an author name](./bsip-10.md#verifying-an-author-name)). The author has to change
    `author.name` to a `.bso` name.
  - An identity-list entry spelled with `.eth` grants nothing. Community owners SHOULD verify the
    intended identity before updating the entry to a `.bso` name or key address.
  - A community whose record still names it `x.eth` cannot be verified by readers who loaded it by
    key: the outcome is **unknown**, and BSIP-10 never migrates on **unknown**. Those readers do not
    follow a [key migration](./bsip-10.md#key-migration) made by repointing `x.eth`, so the
    community has no name-based recovery from a key compromise until it publishes a record named
    `x.bso`.

  The maintainers MUST say all of this when they announce the deployment.
- A rename leaves the original signatures verifiable. Once a community publishes its record as
  `x.bso`, comments signed for `x.eth` lose membership. A node building pages and counts for
  `x.bso` must exclude those comments. Readers reject any page that includes one
  ([BSIP-10 membership rules](./bsip-10.md#community-membership-of-comments)).
- [pkc-js 0.0.169](https://github.com/pkcprotocol/pkc-js/releases/tag/v0.0.169) implements this
  rule. Its database v50 migration removes comments signed for a nonmatching `.eth` community name
  and their descendants. It also removes edits and moderations signed for such names, including
  any bans that depend on those moderation records. This is a local storage decision. Operators
  upgrading a pre-v50 data directory with pkc-js should back up the full directory first.

- **Seed list.** A wrong owner, record, or omission in the seed list is permanent once `SEED_ROOT` is
  deployed, and an entry left unseeded at `SEED_END` is open to anyone. Anyone holding a `.eth` name
  at block `S` receives the `.bso` name, including a holder who had compromised it by then. The list
  MUST be published and checked before deployment, and the seeding check after it.

- **Stale seeded records.** A record copied at block `S` can hold a key its owner has since replaced on
  ENS, possibly because it was compromised. Activated readers of `x.bso` follow the registry, so
  they follow the old key, as a migration back to it, until the owner updates the `.bso` record.
  Nothing in the protocol prevents this. An owner who changes a key on ENS after block `S` SHOULD
  also set it on the `.bso` name, which is possible as soon as the name is seeded. The comparisons
  the maintainers publish ([Seeding](#seeding)) are the only notice an owner gets.

- **Names not on the seed list.** After the opening, anything not seeded is first come, first served.
  That includes a `.eth` name that got its `bitsocial` record after block `S`, a name the list
  builder could not find ([Seed list](#seed-list)), a label or depth the registry rejects, a name
  held by the zero address, and an entry left unseeded at `SEED_END`. Someone else can register `x.bso` and set their own key, and
  under BSIP-10 key migration every activated reader of `x.bso` follows it. Holding `b.bso` also lets
  them create `memes.b.bso` for free. Taking block `S` close to deployment narrows the gap. Owners
  of such names SHOULD register their `.bso` names as soon as public registration opens. That is
  not possible for a name the registry rejects for its label or depth, and it fails when someone
  else registers `x.bso` first. Such a community has three options, with different costs under
  BSIP-10's [membership rules](./bsip-10.md#community-membership-of-comments):
  - Keep the record named `x.eth`. Every comment stays a member, but in an activated client without
    a `.eth` resolver the name is **unknown**, the community loads only by its key address, and
    there is no name-based recovery from a key compromise.
  - Drop the name and use the key address. Comments that carry the current identity key, or no
    `communityPublicKey`, stay members. Comments signed under an earlier key, before a key
    migration, do not.
  - Take a different name. Every comment signed for `x.eth` loses membership, including when the
    new name is `x.bso`.

  Where the owner can still register `x.bso`, an activated reader without a `.eth` resolver loads
  the community only by its key address until the owner has registered it and published a record
  under it.

- **Two registries until clients activate.** Someone who controls `x.eth` but not `x.bso`, for example
  by registering an `x.eth` that expired after block `S`, can move readers on clients that have not
  activated to their own key. Activated clients ignore ENS for `.bso` names, so prompt activation
  limits this.
