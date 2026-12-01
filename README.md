# Escalas 5x2 — sincronismo

Rotina automática do sistema de escalas dos restaurantes. De hora em hora (8h às 23h, horário de
Brasília) ela:

1. baixa do site o banco **cifrado**;
2. aplica e confere as mudanças feitas pelos gerentes no site;
3. publica a escala e os PDFs atualizados;
4. devolve o banco ao site e guarda uma cópia cifrada em `banco/`.

## O banco cifrado

`banco/escalas.cifrado` é o banco do sistema cifrado com Fernet (AES-128 + HMAC-SHA256), depois
de comprimido. Sem a chave (`ESCALAS_BANCO_CHAVE`), que não está neste repositório, o arquivo não
se abre. O histórico do repositório guarda as versões anteriores.

Para abrir uma cópia num computador com o programa e a chave:

```python
from pathlib import Path
from src.publicar.banco_site import decifrar
decifrar(Path("escalas.cifrado").read_bytes(), "<ESCALAS_BANCO_CHAVE>", Path("escalas.sqlite"))
```

## Rodar à mão

Actions › Sincronismo › Run workflow. Campos opcionais: **gerar** (meses, ex.: `2027-02 2027-03`)
e **forçar** (publica mesmo sem mudanças).

O código do sistema fica num repositório privado; os registros desta rotina mostram só contagens.
