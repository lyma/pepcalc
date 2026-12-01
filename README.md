# PepCalc

Calculadora **offline-first** em português brasileiro para reconstituição e diluição de peptídeos. Roda direto no navegador, sem build, sem dependências e sem enviar dados a servidores.

> **Aviso:** ferramenta exclusivamente educativa e para cálculo matemático/pesquisa laboratorial. Não constitui prescrição médica nem incentivo ao uso de substâncias. Confira sempre os cálculos antes de qualquer procedimento.

## Funcionalidades

- **Reconstituição:** massa no frasco, diluente e dose em mcg ou mg; resultado em unidades de seringa U-100, com seringa desenhada em SVG, concentração, volume por dose, doses por frasco e seringa sugerida. Inclui valores sugeridos (chips), presets e alertas para volume baixo ou dose acima da capacidade da seringa.
- **Reversa:** calcula quanto diluente adicionar ao frasco para atingir a dose desejada em unidades.
- **Otimizador:** sugere combinações de frasco, diluente e dose.
- **Conversor:** equivalências entre mcg, mg e unidades U-100.
- **Spray Nasal:** diluente por frasco, mcg por borrifada, concentração e total de borrifadas.
- **Compartilhamento:** copiar o resultado como texto, copiar como imagem PNG (1080×1350) ou compartilhar imagem + texto pela tela nativa do celular — com download do PNG como fallback. Texto e imagem trazem o crédito **PepCalc · pepcalc.com.br**.
- **PWA:** instalável, com service worker e funcionamento offline após o primeiro carregamento.

## Como usar

Para testar apenas a interface e os cálculos, abra `index.html` diretamente no navegador.

Para service worker, instalação, cópia de imagem e download, sirva a pasta por HTTP:

```bash
python3 -m http.server 8000
```

Acesse `http://localhost:8000`. Em `file://`, o registro do service worker é ignorado e as APIs de clipboard/download podem não funcionar.

## Estrutura

| Arquivo | Função |
| --- | --- |
| `index.html` | Toda a interface, CSS e lógica em um único `<script>` inline. |
| `manifest.json` | Metadados da PWA, com ícones PNG em `icons/`. |
| `sw.js` | Service worker: navegação network-first e demais GETs cache-first; `CACHE_VERSION` controla a limpeza do cache antigo. |
| `icons/` | Ícones PNG (192, 512, maskable, apple-touch) e o cartão 1200×630 usado nas prévias de link. |
| `AGENTS.md` | Notas de manutenção para sessões de desenvolvimento. |

Não há backend, persistência de dados do usuário nem etapa de build. A única área de armazenamento local é o Cache Storage do service worker.

## Manutenção

- A cada alteração, suba a versão em dois lugares: o rodapé de `index.html` (`© 2026 by Lyma · vX.Y.Z`) e `CACHE_VERSION` em `sw.js` (`pepcalc-vX.Y.Z`). A versão no rodapé é o indicador visual de que o deploy chegou.
- IDs do DOM são a única ligação entre HTML e JavaScript: renomear um campo exige atualizar `getElementById`, os listeners e os elementos de resultado.
- Os selects de unidade de dose usam `bindDoseUnit(selectId, inputId, recalc)`; registre qualquer select mcg/mg novo no fim do script.
- A imagem compartilhada é gerada por `buildShareSvg()` em SVG e convertida em PNG no navegador; mantenha nela a linha de aviso educativo.
- As fórmulas ficam no objeto puro `math`; abra `http://localhost:8000/?selftest=1` para rodar as verificações automáticas.
- A verificação é manual nas cinco abas. O script inline pode ser checado com `node --check` após extrair o conteúdo de `<script>`.

## Créditos

© 2026 by Lyma · [pepcalc.com.br](https://pepcalc.com.br)
