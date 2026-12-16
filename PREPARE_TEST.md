# PREPARE_TEST.md

Zadanie #8

## Data i godzina (UTC)

`date -u`:

```
Wed Dec 16 21:53:03 UTC 2026
```

## Konfiguracja git w sandboxie

`git config --show-origin --get-all credential.helper`:

```
file:/etc/gitconfig	/usr/local/bin/git-credential-ghtoken
```

`git config --show-origin --get-all user.name`:

```
file:/etc/gitconfig	hermes-sandbox
```

Plik testowy wygenerowany przez agenta-wykonawcę (SDD-061 AC33/AC39, podspec prepare — P10, P12, P16, P17).
Nie zawiera sekretów: token i jego źródło nie są tu kopiowane.
