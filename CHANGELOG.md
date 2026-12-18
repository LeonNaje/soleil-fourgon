# Changelog

## 2026-12-18

### Ajouté
- Carte « Tension de la batterie » : on saisit la tension lue sur la batterie
  (LiFePO4), la page en déduit la charge et la garde avec sa date.
- Bouton « Enregistrer » : avec une clé GitHub (limitée au dépôt), la mesure
  est aussi écrite dans config.json, que lit le widget Android.
- La charge est recalculée depuis le jour de la mesure : météo passée réelle
  jusqu'à aujourd'hui, puis prévisions. Estimation de la charge « ce matin ».
- Au chargement, la page reprend la mesure publiée si elle est plus récente
  (mesure faite depuis un autre appareil).

## 2026-11-18

### Modifié
- Alerte quotidienne : déclenchement automatique (cron) désactivé. Le
  workflow reste lançable manuellement s'il est réactivé.
