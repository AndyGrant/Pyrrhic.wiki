```c++
int tb_probe_root_wdl(
    uint64_t white,    uint64_t black,
    uint64_t kings,    uint64_t queens,
    uint64_t rooks,    uint64_t bishops,
    uint64_t knights,  uint64_t pawns,
    unsigned rule50,   unsigned ep,
    bool     turn,     bool useRule50,
    struct TbRootMoves *results);
```

Calling Conditions:
- Can only be called when neither player has any Castling Rights remaining
- Can only be called when the # of pieces is less than or equal to TB_LARGEST
- Can only be called by one thread at a time

Non-trivial Parameters:
- `rule50` is the fifty-move counter
- `ep` is the Enpassant Square, as described in a typical FEN. If there is no square, the value must be 0
- `turn` must either be PYRRHIC_WHITE, or PYRRHIC_BLACK. Those constants may differ from your own engine
- `useRule50` allows you to disable the 50-move rule
- `results` a pointer to some TbRootMoves struct

Return Value:
- non-zero if all probes were successful
- 0 is any of the probes failed

Additional Notes:
- This is not the most optimal way to rank Root Moves
- This should only be used as a fallback, if `tb_probe_root_dtz` fails
- There is no guarantee about any of the return results correctness if there was a repetition
