# How does it work

These dsi-wifi patches are needed to give WPA/WPA2 support to DS games in nds-bootstrap.
Find the dsi-wifi patch you need by its ARM7 CRC16 code, then download <crc16>.bin and <crc16>.ini and put them in _nds/nds-bootstrap/dsiWifi/. Add DSI_WIFI = 1 in _nds/nds-bootstrap.ini if it isn't present. Then launch the game in DSi mode in nds-bootstrap, and it should be able to connect to the Internet using the DSi/3DS network configuration in the console's System Settings (compatible with WPA/WPA2 networks).

# Currently supported games


| Game                                  | CRC16 |
| ----                                  | ----- |
| Pokémon Diamond, Pearl                | 831D  |
| Pokémon Platinum                      | 7FBD  |
| Pokémon HeartGold, SoulSilver         | 6FEF  |
