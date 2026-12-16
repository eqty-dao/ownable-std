# NFT identity in 0.14

NFT metadata now contains only network, address and id. The id is Uint256 and serializes as a decimal string. lock_service was removed.

Instantiate messages accept NftInput { network, address }, with no caller-supplied token ID. During forging the Ownable contract calls input.into_nft(&msg.ownable_id) and stores the result. This hashes the decoded hexadecimal Ownable ID with Keccak-256, then interprets the 32-byte result as an unsigned big-endian integer. It matches the existing Anchor subject derivation.

Forge the Ownable first, read the calculated id through get_info, then mint the NFT using that id. Derivation performs no EVM query and does not require the NFT to exist. Public NFT actions use bytes32(tokenId) as the Anchor subject.

Consumers must update ownable-std and ownable-std-macros together. Already-issued Ownables retain their packaged contract and signed history; do not rebuild or reinterpret those instances with this new derivation. Linking an existing NFT with an independently assigned ID is a separate mode, outside this automatic derivation.

Release order: publish ownable-std-macros and ownable-std 0.14.0 before merging/releasing consumers that require them. Local cross-repository checks use Cargo patch configuration, not committed machine-local paths.
