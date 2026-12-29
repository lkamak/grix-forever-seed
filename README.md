# Grix Forever seed price database

Rolling mirror of the GrixAffixSniper addon's offline price seed (SeedPriceDB.lua)
for WoW Forever, US PvP Horde (Umbral Market house 113, addon market key Forever:Horde:F).

The latest file is always attached to the [latest release](../../releases/tag/latest):

- manifest.json: sha256, md5, byte sizes, timestamps and the name of the data asset
- manifest.json.sig: RSA-SHA256 signature of manifest.json
- SeedPriceDB-<sha12>.lua.gz: the seed, gzip compressed (content-addressed name)

Assets are refreshed after every hourly collector run. Only public Umbral Market
price data is published here.

**Data by Umbral Market** (https://umbralmarket.com/forever).
