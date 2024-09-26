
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

### Nastavení vaší identifikace na domácích počítačích
- `git config --global user.name "Eliska Holubova"`
- `git config --global user.email "eliska.holubova1@tul.cz"`

### Nastavení vaší identifikace na domácích počítačích
- `git config --global --unset user.name`
- `git config --global --unset user.email`

### Pokud vám tyto příkazy vypisují chybu, zkuste:
- `git config --global --replace-all user.name "Eliska Holubova"`
- `git config --global --replace-all user.email "eliska.holubova1@tul.cz"`