This document explains how incoming blocks are validated in Geth, prior to calling `BlockChain.InsertChain()`, based on the [`release/1.10`](https://github.com/ethereum/go-ethereum/tree/release/1.10) code.

**Step 1:** Blocks received via P2P are enqueued with `BlockFetcher`:

    handler.go/Handle()
        * --No checks--
    > handler.go/handleMessage()
        * Message size ≤ 10*1024*1024
    > handlers.go/handleNewBlock()
        * Block decodes validly using RLP
        * Block number ≤ 2^64
        * Difficulty ≤ 2^80
        * Extra data ≤ 1024*100 bytes
        * Base fee ≤ 2^256
        * Total difficulty ≤ 2^100
        * Block uncle hash is computed correctly
        * Block hash is computed correctly
    > handler_eth.go/ethHandler.Handle()
        * --No checks--
    > handler_eth.go/ethHandler.HandleBlockBroadcast()
        * --No checks--
    > block_fetcher.go/BlockFetcher.Enqueue()
        * --No checks--

**Step 2:** The enqueued blocks are retrieved and added to `BlockFetcher`'s internal queue:

    block_fetcher.go/BlockFetcher.start()
        * --No checks--
    > block_fetcher.go/BlockFetcher.loop()
        * --No checks--
    > block_fetcher.go/BlockFetcher.enqueue()
        * Blocks enqueued by sending peer < 64
        * Block number ≥ chain height - 7
        * Block number ≤ chain height + 32

**Step 3:** The internally-enqueued blocks are retrieved and processed:

    block_fetcher.go/BlockFetcher.start()
        * --No checks--
    > block_fetcher.go/BlockFetcher.loop()
        * Block number ≥ chain height - 7
    > block_fetcher.go/BlockFetcher.importBlocks()
        * Has already stored block's parent
        * Header is valid (checks differ between Beacon, Clique and Ethash)
    > anonymous inserter() function in handler.go/newHandler()
        * Has already synced up to the checkpoint
        * Isn't in snap-sync mode
    > blockchain.go/BlockChain.InsertChain()
        * --Not documented here--

**N.B.** There are additional checks around whether the node has started/completed the shift from PoW to PoS. These are not included above.