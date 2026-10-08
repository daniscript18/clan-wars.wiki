# Dependencies

Enabled runtime dependencies are deliberately minimal: MySQL, Pawn.CMD, sscanf, samp-bcrypt and crashdetect. YSI `y_iterate` is the only additional library include currently used.

Streamer, PawnPlus, Pawn.RakNet, Discord Connector, FCNPC and ColAndreas are bundled but disabled. They will be enabled only when a concrete feature requires them, which keeps startup, compatibility and debugging simpler.
