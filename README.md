# Nostr Specialist Skill

Protocol-first Nostr skill for AI agents.

This skill is focused on NIP-level interoperability and stays agnostic to specific client products.

Maintainer profile: https://github.com/strhodler
Repository: https://github.com/strhodler/nostr-specialist

## What it covers

- Event semantics, signing, validation, and compatibility baselines
- Relay behavior, capability negotiation, routing, and discovery
- Identity and auth flows (`NIP-05`, `NIP-07`, `NIP-42`, `NIP-46`)
- Messaging and encryption (`NIP-17`, `NIP-44`, `NIP-59`)
- Wallet and zap flows (`NIP-47`, `NIP-57`, related NIPs)
- Media/storage and HTTP auth (`NIP-94`, `NIP-96`, `NIP-B7`, `NIP-98`)
- NIP status hygiene (active, deprecated, unrecommended, replaced)

## Install

Use the Skills CLI:

```bash
npx skills add strhodler/nostr-specialist
```

GitHub URL form:

```bash
npx skills add https://github.com/strhodler/nostr-specialist
```

## How this gets listed on skills.sh

Per the Skills FAQ, leaderboard listing is automatic once users install your repo with:

```bash
npx skills add strhodler/nostr-specialist
```

Install telemetry is anonymous and aggregated. There is no manual submission form for leaderboard inclusion.

Reference: https://skills.sh/docs/faq

## Skill structure

```text
nostr-specialist/
  SKILL.md
  README.md
  references/
    nips-index.md
    nip-priority-matrix.md
    protocol-checklists.md
    *.md (canonical NIP references)
```

## Notes

- `SKILL.md` is the activation/usage entry point for agents.
- `references/nips-index.md` maps NIP -> title -> status -> local file.
- `references/nip-priority-matrix.md` provides a protocol-domain priority baseline.
- `references/protocol-checklists.md` provides compatibility validation checklists.
- NDK can be used as an implementation layer, but protocol truth comes from NIPs.

## List

- [NIP-01: Basic protocol flow description](01.md)
- [NIP-02: Follow List](02.md)
- [NIP-03: OpenTimestamps Attestations for Events](03.md)
- [NIP-04: Encrypted Direct Message](04.md) --- **unrecommended**: deprecated in favor of [NIP-17](17.md)
- [NIP-05: Mapping Nostr keys to DNS-based internet identifiers](05.md)
- [NIP-06: Basic key derivation from mnemonic seed phrase](06.md)
- [NIP-07: `window.nostr` capability for web browsers](07.md)
- [NIP-08: Handling Mentions](08.md) --- **unrecommended**: deprecated in favor of [NIP-27](27.md)
- [NIP-09: Event Deletion Request](09.md)
- [NIP-10: Text Notes and Threads](10.md)
- [NIP-11: Relay Information Document](11.md)
- [NIP-13: Proof of Work](13.md)
- [NIP-14: Subject tag in text events](14.md)
- [NIP-15: Nostr Marketplace (for resilient marketplaces)](15.md)
- [NIP-17: Private Direct Messages](17.md)
- [NIP-18: Reposts](18.md)
- [NIP-19: bech32-encoded entities](19.md)
- [NIP-21: `nostr:` URI scheme](21.md)
- [NIP-22: Comment](22.md)
- [NIP-23: Long-form Content](23.md)
- [NIP-24: Extra metadata fields and tags](24.md)
- [NIP-25: Reactions](25.md)
- [NIP-26: Delegated Event Signing](26.md) --- **unrecommended**: adds unnecessary burden for little gain
- [NIP-27: Text Note References](27.md)
- [NIP-28: Public Chat](28.md)
- [NIP-29: Relay-based Groups](29.md)
- [NIP-30: Custom Emoji](30.md)
- [NIP-31: Dealing with Unknown Events](31.md)
- [NIP-32: Labeling](32.md)
- [NIP-34: `git` stuff](34.md)
- [NIP-35: Torrents](35.md)
- [NIP-36: Sensitive Content](36.md)
- [NIP-37: Draft Events](37.md)
- [NIP-38: User Statuses](38.md)
- [NIP-39: External Identities in Profiles](39.md)
- [NIP-40: Expiration Timestamp](40.md)
- [NIP-42: Authentication of clients to relays](42.md)
- [NIP-43: Relay Access Metadata and Requests](43.md)
- [NIP-44: Encrypted Payloads (Versioned)](44.md)
- [NIP-45: Counting results](45.md)
- [NIP-46: Nostr Remote Signing](46.md)
- [NIP-47: Nostr Wallet Connect](47.md)
- [NIP-48: Proxy Tags](48.md)
- [NIP-49: Private Key Encryption](49.md)
- [NIP-50: Search Capability](50.md)
- [NIP-51: Lists](51.md)
- [NIP-52: Calendar Events](52.md)
- [NIP-53: Live Activities](53.md)
- [NIP-54: Wiki](54.md)
- [NIP-55: Android Signer Application](55.md)
- [NIP-56: Reporting](56.md)
- [NIP-57: Lightning Zaps](57.md)
- [NIP-58: Badges](58.md)
- [NIP-59: Gift Wrap](59.md)
- [NIP-5A: Pubkey Static Websites](5A.md)
- [NIP-60: Cashu Wallet](60.md)
- [NIP-61: Nutzaps](61.md)
- [NIP-62: Request to Vanish](62.md)
- [NIP-64: Chess (PGN)](64.md)
- [NIP-65: Relay List Metadata](65.md)
- [NIP-66: Relay Discovery and Liveness Monitoring](66.md)
- [NIP-68: Picture-first feeds](68.md)
- [NIP-69: Peer-to-peer Order events](69.md)
- [NIP-70: Protected Events](70.md)
- [NIP-71: Video Events](71.md)
- [NIP-72: Moderated Communities](72.md)
- [NIP-73: External Content IDs](73.md)
- [NIP-75: Zap Goals](75.md)
- [NIP-77: Negentropy Syncing](77.md)
- [NIP-78: Application-specific data](78.md)
- [NIP-7D: Threads](7D.md)
- [NIP-84: Highlights](84.md)
- [NIP-85: Trusted Assertions](85.md)
- [NIP-86: Relay Management API](86.md)
- [NIP-87: Ecash Mint Discoverability](87.md)
- [NIP-88: Polls](88.md)
- [NIP-89: Recommended Application Handlers](89.md)
- [NIP-90: Data Vending Machines](90.md)
- [NIP-92: Media Attachments](92.md)
- [NIP-94: File Metadata](94.md)
- [NIP-96: HTTP File Storage Integration](96.md) --- **unrecommended**: replaced by blossom APIs
- [NIP-98: HTTP Auth](98.md)
- [NIP-99: Classified Listings](99.md)
- [NIP-A0: Voice Messages](A0.md)
- [NIP-A4: Public Messages](A4.md)
- [NIP-B0: Web Bookmarks](B0.md)
- [NIP-B7: Blossom](B7.md)
- [NIP-BE: Nostr BLE Communications Protocol](BE.md)
- [NIP-C0: Code Snippets](C0.md)
- [NIP-C7: Chats](C7.md)
- [NIP-EE: E2EE Messaging using MLS Protocol](EE.md) --- **unrecommended**: superseded by the [Marmot Protocol](https://github.com/marmot-protocol/marmot)

## Event Kinds
| kind          | description                     | NIP                                    |
| ------------- | ------------------------------- | -------------------------------------- |
| `0`           | User Metadata                   | [01](01.md)                            |
| `1`           | Short Text Note                 | [10](10.md)                            |
| `2`           | Recommend Relay                 | 01 (deprecated)                        |
| `3`           | Follows                         | [02](02.md)                            |
| `4`           | Encrypted Direct Messages       | [04](04.md)                            |
| `5`           | Event Deletion Request          | [09](09.md)                            |
| `6`           | Repost                          | [18](18.md)                            |
| `7`           | Reaction                        | [25](25.md)                            |
| `8`           | Badge Award                     | [58](58.md)                            |
| `9`           | Chat Message                    | [C7](C7.md)                            |
| `10`          | Group Chat Threaded Reply       | 29 (deprecated)                        |
| `11`          | Thread                          | [7D](7D.md)                            |
| `12`          | Group Thread Reply              | 29 (deprecated)                        |
| `13`          | Seal                            | [59](59.md)                            |
| `14`          | Direct Message                  | [17](17.md)                            |
| `15`          | File Message                    | [17](17.md)                            |
| `16`          | Generic Repost                  | [18](18.md)                            |
| `17`          | Reaction to a website           | [25](25.md)                            |
| `20`          | Picture                         | [68](68.md)                            |
| `21`          | Video Event                     | [71](71.md)                            |
| `22`          | Short-form Portrait Video Event | [71](71.md)                            |
| `24`          | Public Message                  | [A4](A4.md)                            |
| `30`          | internal reference              | [NKBIP-03]                             |
| `31`          | external web reference          | [NKBIP-03]                             |
| `32`          | hardcopy reference              | [NKBIP-03]                             |
| `33`          | prompt reference                | [NKBIP-03]                             |
| `40`          | Channel Creation                | [28](28.md)                            |
| `41`          | Channel Metadata                | [28](28.md)                            |
| `42`          | Channel Message                 | [28](28.md)                            |
| `43`          | Channel Hide Message            | [28](28.md)                            |
| `44`          | Channel Mute User               | [28](28.md)                            |
| `62`          | Request to Vanish               | [62](62.md)                            |
| `64`          | Chess (PGN)                     | [64](64.md)                            |
| `443`         | KeyPackage                      | [Marmot](marmot)                       |
| `444`         | Welcome Message                 | [Marmot](marmot)                       |
| `445`         | Group Event                     | [Marmot](marmot)                       |
| `818`         | Merge Requests                  | [54](54.md)                            |
| `1018`        | Poll Response                   | [88](88.md)                            |
| `1021`        | Bid                             | [15](15.md)                            |
| `1022`        | Bid confirmation                | [15](15.md)                            |
| `1040`        | OpenTimestamps                  | [03](03.md)                            |
| `1059`        | Gift Wrap                       | [59](59.md)                            |
| `1063`        | File Metadata                   | [94](94.md)                            |
| `1068`        | Poll                            | [88](88.md)                            |
| `1111`        | Comment                         | [22](22.md)                            |
| `1222`        | Voice Message                   | [A0](A0.md)                            |
| `1244`        | Voice Message Comment           | [A0](A0.md)                            |
| `1311`        | Live Chat Message               | [53](53.md)                            |
| `1337`        | Code Snippet                    | [C0](C0.md)                            |
| `1617`        | Patches                         | [34](34.md)                            |
| `1618`        | Pull Requests                   | [34](34.md)                            |
| `1619`        | Pull Request Updates            | [34](34.md)                            |
| `1621`        | Issues                          | [34](34.md)                            |
| `1622`        | Git Replies (deprecated)        | [34](34.md)                            |
| `1630`-`1633` | Status                          | [34](34.md)                            |
| `1971`        | Problem Tracker                 | [nostrocket][nostrocket]               |
| `1984`        | Reporting                       | [56](56.md)                            |
| `1985`        | Label                           | [32](32.md)                            |
| `1986`        | Relay reviews                   |                                        |
| `1987`        | AI Embeddings / Vector lists    | [NKBIP-02]                             |
| `2003`        | Torrent                         | [35](35.md)                            |
| `2004`        | Torrent Comment                 | [35](35.md)                            |
| `2022`        | Coinjoin Pool                   | [joinstr][joinstr]                     |
| `4550`        | Community Post Approval         | [72](72.md)                            |
| `5000`-`5999` | Job Request                     | [90](90.md)                            |
| `6000`-`6999` | Job Result                      | [90](90.md)                            |
| `7000`        | Job Feedback                    | [90](90.md)                            |
| `7374`        | Reserved Cashu Wallet Tokens    | [60](60.md)                            |
| `7375`        | Cashu Wallet Tokens             | [60](60.md)                            |
| `7376`        | Cashu Wallet History            | [60](60.md)                            |
| `7516`        | Geocache log                    | [geocaching][geocaching]               |
| `7517`        | Geocache proof of find          | [geocaching][geocaching]               |
| `8000`        | Add User                        | [43](43.md)                            |
| `8001`        | Remove User                     | [43](43.md)                            |
| `9000`-`9030` | Group Control Events            | [29](29.md)                            |
| `9041`        | Zap Goal                        | [75](75.md)                            |
| `9321`        | Nutzap                          | [61](61.md)                            |
| `9467`        | Tidal login                     | [Tidal-nostr]                          |
| `9734`        | Zap Request                     | [57](57.md)                            |
| `9735`        | Zap                             | [57](57.md)                            |
| `9802`        | Highlights                      | [84](84.md)                            |
| `10000`       | Mute list                       | [51](51.md)                            |
| `10001`       | Pin list                        | [51](51.md)                            |
| `10002`       | Relay List Metadata             | [65](65.md), [51](51.md)               |
| `10003`       | Bookmark list                   | [51](51.md)                            |
| `10004`       | Communities list                | [51](51.md)                            |
| `10005`       | Public chats list               | [51](51.md)                            |
| `10006`       | Blocked relays list             | [51](51.md)                            |
| `10007`       | Search relays list              | [51](51.md)                            |
| `10008`       | Profile Badges                  | [51](51.md), [58](58.md)               |
| `10009`       | User groups                     | [51](51.md), [29](29.md)               |
| `10011`       | External Identities             | [39](39.md)                            |
| `10012`       | Favorite relays list            | [51](51.md)                            |
| `10013`       | Private event relay list        | [37](37.md)                            |
| `10015`       | Interests list                  | [51](51.md)                            |
| `10019`       | Nutzap Mint Recommendation      | [61](61.md)                            |
| `10020`       | Media follows                   | [51](51.md)                            |
| `10030`       | User emoji list                 | [51](51.md)                            |
| `10050`       | Relay list to receive DMs       | [51](51.md), [17](17.md)               |
| `10051`       | KeyPackage Relays List          | [Marmot](marmot)                       |
| `10063`       | User server list                | [Blossom][blossom]                     |
| `10096`       | File storage server list        | [96](96.md) (deprecated)               |
| `10166`       | Relay Monitor Announcement      | [66](66.md)                            |
| `10312`       | Room Presence                   | [53](53.md)                            |
| `10377`       | Proxy Announcement              | [Nostr Epoxy][nostr-epoxy]             |
| `11111`       | Transport Method Announcement   | [Nostr Epoxy][nostr-epoxy]             |
| `13194`       | Wallet Info                     | [47](47.md)                            |
| `13534`       | Membership Lists                | [43](43.md)                            |
| `14388`       | User Sound Effect Lists         | [Corny Chat][cornychat-usersoundlist]  |
| `15128`       | Root nsite manifest             | [5A](5A.md)                            |
| `17375`       | Cashu Wallet Event              | [60](60.md)                            |
| `21000`       | Lightning Pub RPC               | [Lightning.Pub][lnpub]                 |
| `22242`       | Client Authentication           | [42](42.md)                            |
| `23194`       | Wallet Request                  | [47](47.md)                            |
| `23195`       | Wallet Response                 | [47](47.md)                            |
| `24133`       | Nostr Connect                   | [46](46.md)                            |
| `24242`       | Blobs stored on mediaservers    | [Blossom][blossom]                     |
| `27235`       | HTTP Auth                       | [98](98.md)                            |
| `28934`       | Join Request                    | [43](43.md)                            |
| `28935`       | Invite Request                  | [43](43.md)                            |
| `28936`       | Leave Request                   | [43](43.md)                            |
| `30000`       | Follow sets                     | [51](51.md)                            |
| `30001`       | Generic lists                   | 51 (deprecated)                        |
| `30002`       | Relay sets                      | [51](51.md)                            |
| `30003`       | Bookmark sets                   | [51](51.md)                            |
| `30004`       | Curation sets                   | [51](51.md)                            |
| `30005`       | Video sets                      | [51](51.md)                            |
| `30006`       | Picture sets                    | [51](51.md)                            |
| `30007`       | Kind mute sets                  | [51](51.md)                            |
| `30008`       | Badge sets                      | [51](51.md), [58](58.md)               |
| `30009`       | Badge Definition                | [58](58.md)                            |
| `30015`       | Interest sets                   | [51](51.md)                            |
| `30017`       | Create or update a stall        | [15](15.md)                            |
| `30018`       | Create or update a product      | [15](15.md)                            |
| `30019`       | Marketplace UI/UX               | [15](15.md)                            |
| `30020`       | Product sold as an auction      | [15](15.md)                            |
| `30023`       | Long-form Content               | [23](23.md)                            |
| `30024`       | Draft Long-form Content         | [23](23.md)                            |
| `30030`       | Emoji sets                      | [51](51.md)                            |
| `30040`       | Curated Publication Index       | [NKBIP-01]                             |
| `30041`       | Curated Publication Content     | [NKBIP-01]                             |
| `30063`       | Release artifact sets           | [51](51.md)                            |
| `30078`       | Application-specific Data       | [78](78.md)                            |
| `30166`       | Relay Discovery                 | [66](66.md)                            |
| `30267`       | App curation sets               | [51](51.md)                            |
| `30311`       | Live Event                      | [53](53.md)                            |
| `30312`       | Interactive Room                | [53](53.md)                            |
| `30313`       | Conference Event                | [53](53.md)                            |
| `30315`       | User Statuses                   | [38](38.md)                            |
| `30382`       | User Trusted Assertion          | [85](85.md)                            |
| `30383`       | Event Trusted Assertion         | [85](85.md)                            |
| `30384`       | Addressable Trusted Assertion   | [85](85.md)                            |
| `30388`       | Slide Set                       | [Corny Chat][cornychat-slideset]       |
| `30402`       | Classified Listing              | [99](99.md)                            |
| `30403`       | Draft Classified Listing        | [99](99.md)                            |
| `30617`       | Repository announcements        | [34](34.md)                            |
| `30618`       | Repository state announcements  | [34](34.md)                            |
| `30818`       | Wiki article                    | [54](54.md)                            |
| `30819`       | Redirects                       | [54](54.md)                            |
| `31234`       | Draft Event                     | [37](37.md)                            |
| `31388`       | Link Set                        | [Corny Chat][cornychat-linkset]        |
| `31890`       | Feed                            | [NUD: Custom Feeds][NUD: Custom Feeds] |
| `31922`       | Date-Based Calendar Event       | [52](52.md)                            |
| `31923`       | Time-Based Calendar Event       | [52](52.md)                            |
| `31924`       | Calendar                        | [52](52.md)                            |
| `31925`       | Calendar Event RSVP             | [52](52.md)                            |
| `31989`       | Handler recommendation          | [89](89.md)                            |
| `31990`       | Handler information             | [89](89.md)                            |
| `32267`       | Software Application            |                                        |
| `32388`       | User Room Favorites             | [Corny Chat][cornychat-roomfavorites]  |
| `33388`       | High Scores                     | [Corny Chat][cornychat-highscores]     |
| `34235`       | Addressable Video Event         | [71](71.md)                            |
| `34236`       | Addressable Short Video Event   | [71](71.md)                            |
| `34388`       | Sound Effects                   | [Corny Chat][cornychat-soundeffects]   |
| `34550`       | Community Definition            | [72](72.md)                            |
| `34128`       | Legacy nsite manifest           | [5A](5A.md) (deprecated)               |
| `35128`       | Named nsite manifest            | [5A](5A.md)                            |
| `38172`       | Cashu Mint Announcement         | [87](87.md)                            |
| `38173`       | Fedimint Announcement           | [87](87.md)                            |
| `37516`       | Geocache listing                | [geocaching](geocaching)               |
| `38383`       | Peer-to-peer Order events       | [69](69.md)                            |
| `39000-9`     | Group metadata events           | [29](29.md)                            |
| `39089`       | Starter packs                   | [51](51.md)                            |
| `39092`       | Media starter packs             | [51](51.md)                            |
| `39701`       | Web bookmarks                   | [B0](B0.md)                            |
