# SQL Mini-Project (SQLite) — VG Sales + Dragon Quest

Mini projet pour démontrer une première approche SQL (SQLite) sur le dataset `vgsales`.
Focus : analyses autour de la licence **Dragon Quest / Dragon Warrior**.

## Run
- Ouvrir le notebook et exécuter toutes les cellules.
- Le notebook charge `data/vgsales.csv`, crée `games.db` en local, puis exécute les requêtes SQL.

## Contenu
- Requêtes de base : SELECT/WHERE/ORDER BY/GROUP BY/HAVING
- CTE (`WITH`) et window functions (`ROW_NUMBER`) : top-N par groupe, top par région
- Analyse Dragon Quest : top global, top par région, plateformes et tendances temporelles

## Notes / Limites
- Dataset historique et ancien : la granularité correspond à des entrées “jeu x plateforme”.
- Matching de franchise par `LIKE '%Dragon Quest%'` / `'%Dragon Warrior%'`.
