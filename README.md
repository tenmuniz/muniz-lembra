# Muniz Lembra — canal de atualização

Este repositório não guarda o código do app. Ele existe por um motivo só:
publicar o `updates.json` que o próprio Muniz Lembra consulta para se atualizar.

O app lê este endereço ao abrir **Ajustes → Atualização**:

```
https://raw.githubusercontent.com/tenmuniz/muniz-lembra/main/updates.json
```

## Formato

```json
{
  "version": "1.1.0",
  "apkUrl": "https://github.com/tenmuniz/muniz-lembra/releases/download/1.1.0/MunizLembra-1.1.0.apk",
  "notes": "O que mudou nesta versão"
}
```

- `version` é comparado **numericamente por segmento** com a versão instalada.
  `1.10.0` é mais novo que `1.9.0`. O app nunca rebaixa nem reinstala a mesma
  versão.
- `apkUrl` precisa apontar direto para o arquivo `.apk` de uma release.
- `notes` aparece no cartão de atualização antes de o usuário tocar em
  *Atualizar agora*.

## Como publicar uma versão nova

1. Suba o APK assinado como asset de uma release com a tag igual à versão:

   ```powershell
   gh release create 1.2.0 .\MunizLembra-1.2.0.apk --repo tenmuniz/muniz-lembra --title "Muniz Lembra 1.2.0"
   ```

2. Atualize `version`, `apkUrl` e `notes` no `updates.json`.

Na próxima vez que o usuário abrir os Ajustes, o app já oferece a atualização.

## Limite honesto

O app baixa e abre o instalador do Android, mas **não instala sozinho**: o
sistema exige que o usuário autorize "instalar apps desconhecidos" e confirme a
instalação. Nenhum app de fora da loja pode pular essas duas telas.
