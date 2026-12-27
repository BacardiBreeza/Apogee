# Azuras map pack

Compatible with Apogee 0.9.6's Map Maker. This is a data update, not a new mod JAR.

- [minecraft_azuras.json](minecraft_azuras.json): 47 curated areas, all hidden until found for new imports.
- [wayfinder-catalogue.json](wayfinder-catalogue.json): all 59 public destination names and matching/verification status. Entries without verified locations are not map areas.
- [marker-icons.json](marker-icons.json): 43 original PNG symbols encoded as base64, with generic and provincial mappings. These are assets for future client integration, not rendered by the existing 0.9.6 compass.

## Import

Open Map Maker for the correct Azuras world, select the world settings, then **Files → Bring one in** and choose the map JSON. The importer adds missing IDs only, preserves existing local area definitions, and writes through the existing mapmaker save/backup workflow. Apogee reloads the map automatically. No mod reinstall is required for this data update.

The review map adds Tahaer'amonn and Bronze Syndicate using coordinates from public forum invitations. Their provisional discovery radii and precise Wayfinder endpoints require in-world verification. Valenne and Karovya remain review items. The other unlocated destinations remain catalogued but disabled; no fictional positions or private character information is included.

Sources: [Wayfinder](https://www.lordofthecraft.net/forums/topic/268059-tech-update-wayfinder/), [Imperial survey](https://www.lordofthecraft.net/forums/topic/270845-map-of-the-imperial-crownlands-671-aa/), [Idunian survey](https://www.lordofthecraft.net/forums/topic/272793-map-of-idunia-307-sa/), [Tahaer'amonn](https://www.lordofthecraft.net/forums/topic/270389-open-letter-the-clerics-of-tahaeramonn/), [Bronze Syndicate](https://www.lordofthecraft.net/forums/topic/268250-bronze-syndicate-of-the-maker/).

Do not distribute these catalogue coordinates as character knowledge. Discovery remains local and character-specific. No automatic server commands.
