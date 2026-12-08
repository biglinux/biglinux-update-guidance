# biglinux-update-guidance

BigLinux's update guidance: the steps of an update announcement, written as
rules that Pamac follows. The announcement is still needed for people who
update with another program or an older Pamac.

## Write a rule

Add it to `guidance-v1.json`, in
`biglinux-update-guidance/usr/share/pamac/update-guidance/biglinux/`. The
format, every action and examples are in `docs/update-guidance.md` of
[Pamac's source](https://github.com/biglinux/pamac), on the branch that
brings update guidance.

## When to publish

Core, extra and multilib come straight from Manjaro's servers, and this
package from BigLinux's, so the two never arrive in one sync:

- A rule for a package Manjaro is about to update names that package and its
  versions (`from_below`, `to_at_least`). Publish it before the update
  reaches Manjaro stable: Pamac reads the installed rules when the update
  brings no newer version of this package.
- A rule for machines that already have the update uses
  `provider_from_below`. It fires once, on the update of this package that
  brings it, so do not publish it before the packages it needs.

Pamac reads this package only where a version that provides
`pamac-update-checks=1` was already installed before the update.

## Check before publishing

```sh
pamac guidance check biglinux-update-guidance/usr/share/pamac/update-guidance/biglinux \
    --db /var/lib/pacman/sync/core.db --db /var/lib/pacman/sync/extra.db \
    --db /var/lib/pacman/sync/multilib.db --db /var/lib/pacman/sync/biglinux-priority.db \
    --db /var/lib/pacman/sync/biglinux-stable.db --db /var/lib/pacman/sync/biglinux-extra.db
```

From the second publication on, add `--previous FILE` for each
`guidance-v1.json` published before, taken from this repository's history:
without them the check cannot see a reused id or a rule changed without a new
`revision`.

----------------

# biglinux-update-guidance

As orientações de atualização do BigLinux: os passos de um aviso de
atualização, escritos como regras que o Pamac segue. O aviso continua
necessário para quem atualiza com outro programa ou com um Pamac mais antigo.

## Escrever uma regra

Adicione-a ao `guidance-v1.json`, em
`biglinux-update-guidance/usr/share/pamac/update-guidance/biglinux/`. O
formato, todas as ações e exemplos estão em `docs/update-guidance.md` do
[código do Pamac](https://github.com/biglinux/pamac), no ramo que traz as
orientações de atualização.

## Quando publicar

O core, o extra e o multilib vêm direto dos servidores do Manjaro, e este
pacote, dos servidores do BigLinux. Os dois nunca chegam na mesma
sincronização:

- A regra para um pacote que o Manjaro vai atualizar cita esse pacote e as
  versões dele (`from_below`, `to_at_least`). Publique-a antes de a
  atualização chegar ao Manjaro stable: o Pamac lê as regras instaladas
  quando a atualização não traz uma versão mais nova deste pacote.
- A regra para máquinas que já receberam a atualização usa
  `provider_from_below`. Ela vale uma única vez, na atualização deste pacote
  que a traz, então não a publique antes dos pacotes de que ela precisa.

O Pamac só lê este pacote onde uma versão que fornece
`pamac-update-checks=1` já estava instalada antes da atualização.

## Verificar antes de publicar

Use o comando `pamac guidance check` acima. A partir da segunda publicação,
acrescente `--previous ARQUIVO` para cada `guidance-v1.json` já publicado,
tirado do histórico deste repositório: sem eles a verificação não percebe um
id reutilizado nem uma regra alterada sem um novo `revision`.
