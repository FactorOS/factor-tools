# factor-tools

Ferramentas que os agentes dos packs do Factor OS instalam no repositório de evidências, em `.factor/ferramentas/`.

## gera_evidencias

Gera o `README.md` e o `evidencias.html` de uma rodada de verificação (Fase 5) a partir do `resultados.json`, e confere os dados e os arquivos de evidência.

- Script: [`gera_evidencias/gera_evidencias.py`](gera_evidencias/gera_evidencias.py), só biblioteca padrão do Python 3.
- Formato de entrada: [`gera_evidencias/FORMATO-RESULTADOS.md`](gera_evidencias/FORMATO-RESULTADOS.md).

Uso:

```
python3 gera_evidencias.py <pasta-da-rodada> [--embutir]
python3 gera_evidencias.py <pasta-da-rodada> --confere
```

### Versões

| Tag | Versão | sha256 de `gera_evidencias.py` |
|---|---|---|
| `gera-evidencias-v1.2.0` | 1.2.0 | `09f83b07af6e9c57bea49f27e07360063b46d32aeecc190afdfb489ec3dd4788` |

Os packs fixam a tag e conferem o sha256 antes de instalar. Para mudar o script, publique uma tag nova; não mova uma tag existente.
