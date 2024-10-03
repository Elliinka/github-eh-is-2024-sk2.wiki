
## Základní git příkazy
- `git clone`
- `git fetch`
- `git branch`
- `git pull`
- `git push`

## Identifikace pro Git

### Ověření, jak je to nastaveno aktuálně
- `git config user.name`
- `git config user.email`

### Nastavení vaší identifikace pro commity na školních počítačích
- `git config user.name "Eliska Holubova"`
- `git config user.email "eliska.holubova1@tul.cz"`

### Řešení problémů s Gitem (zejména na školních počítačích)
- Pokud nám `Git `při pokusu o `git push` zahlásí chybu tohoto typu
`remote: Permission to Osoba1/github-dp-is-2024-sk2.git denied to Osoba2. fatal: unable to access 'https://github.com/Osoba1/github-dp-is-2024-sk2.git/': The requested URL returned error: 403`

Mělo by pomoci spustit ve Windows `Správce pověření`  > `Přihlašovací údaje systému Windows` > podívat se do sekce `Obecné přihlašovací údaje` > případně odebrat `GitHub - https://api.github.com/Osoba2` (pokud ho tam vidíme)

### Ověření napojení na REPO
- ověření vzdáleného repozitáře (origin): `git remote -v`
- simulace **push**: `git push --dry-run`

### Nastavení vaší identifikace na domácích počítačích
- `git config --global user.name "Eliska Holubova"`
- `git config --global user.email "eliska.holubova1@tul.cz"`

### Nastavení vaší identifikace na domácích počítačích
- `git config --global --unset user.name`
- `git config --global --unset user.email`

### Pokud vám tyto příkazy vypisují chybu, zkuste:
- `git config --global --replace-all user.name "Eliska Holubova"`
- `git config --global --replace-all user.email "eliska.holubova1@tul.cz"`