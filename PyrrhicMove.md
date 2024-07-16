`uint16_t PyrrhicMove` values are contained inside of `TbRootMove` structs, which are used when passing a `TbRootMoves` struct to `tb_probe_root_dtz()` or `tb_probe_root_wdl()`. Converting a `PyrrhicMove` to your own engine's encoding is aided with the following macros.

To help convert the move encoding, the following macros exist:
- `PYRRHIC_MOVE_TO(x)` returns an `uint16_t` to-square
- `PYRRHIC_MOVE_FROM(x)` returns an `uint16_t` from-square
- `PYRRHIC_MOVE_IS_ENPASS(x)` returns `1` if Enpassant, otherwise `0`
- `PYRRHIC_MOVE_IS_QPROMO(x)` returns `1` if a Queen Promotion, otherwise `0`
- `PYRRHIC_MOVE_IS_RPROMO(x)` returns `1` if a Rook Promotion, otherwise `0`
- `PYRRHIC_MOVE_IS_BPROMO(x)` returns `1` if a Knight Promotion, otherwise `0`
- `PYRRHIC_MOVE_IS_NPROMO(x)` returns `1` if a Bishop Promotion, otherwise `0`