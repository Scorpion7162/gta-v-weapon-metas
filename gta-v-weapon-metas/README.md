# GTA V Legacy weapon metadata

- by-weapon contains one CWeaponInfo XML entry per weapon, named after the internal weapon ID. For a complete game or FiveM metadata file, start with the original in the archive export.
- originals preserves the archive paths and original bytes of the extracted metadata files with weapon in their name, including vehicle weapons and supporting metadata.
- weapon-sources.csv lists the source of every weapon definition. Selected marks the source used in by-weapon. Selection prefers DLC patches, then DLC archives, then update archives, then base archives. Ties use archive path order. Selection is for browsing and does not emulate game load order.
- Recoil and spread fields include RecoilAccuracyMax, RecoilErrorTime, RecoilRecoveryRate, RecoilShakeAmplitude and AccuracySpread.
- CodeWalker could not parse update/update_backup.rpf. The backup and mods were excluded.
