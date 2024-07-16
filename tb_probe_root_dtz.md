```c++
int tb_probe_root_dtz(
    uint64_t white,    uint64_t black,
    uint64_t kings,    uint64_t queens,
    uint64_t rooks,    uint64_t bishops,
    uint64_t knights,  uint64_t pawns,
    unsigned rule50,   unsigned ep,
    bool     turn,     bool hasRepeated,
    bool useRule50,    struct TbRootMoves *results);
```

Calling Conditions:
- Can only be called when neither player has any Castling Rights remaining
- Can only be called when the # of pieces is less than TB_LARGEST
- Can only be called by one thread at a time

Non-trivial Parameters:
- `rule50` is the fifty-move counter
- `ep` is the Enpassant Square, as described in a typical FEN. If there is no square, the value must be 0
- `turn` must either be PYRRHIC_WHITE, or PYRRHIC_BLACK. Those constants may differ from your own engine
- `hasRepeated` indicates whether the position has occurred before in the current game
- `useRule50` allows you to disable the 50-move rule
- `results` a pointer to some `TbRootMoves` struct

Return Value:
- non-zero if all probes were successful
- `0` is any of the probes failed

Additional Notes:
- Most optimal function for ranking and possibly "Filtering" Root Moves
- Any individual `TbRootMove` sharing the greatest `TbRootMove`'s rank will lead to optimal play
- `hasRepeated` is the critical value to allow this, since optimal play avoids repetitions
- Losing moves are ranked equally unless a 50-move draw is in sight