# ctm-public

Fichiers publics de **Company Transport Manager** (le code du jeu est dans un dépôt privé) :

- `docs/` : pages publiées avec GitHub Pages (politique de confidentialité) ;
- `.github/workflows/update-fuel.yml` : récupère le cours du Brent 1×/jour (Alpha Vantage,
  secret `ALPHAVANTAGE_KEY`) et publie `fuel.json` sur la branche `fuel-data`, lu par le jeu.
