# Painel de Expedição — acompanhamento diário de transportadoras

Dashboard em HTML puro (sem dependências, sem backend) para acompanhar a eficiência diária de expedição por transportadora: programados, concluídos, pendentes, no-show e veículos retidos no pátio (D-2 / D-3).

> **Os dados deste repositório são fictícios.** Nomes de empresa e transportadoras foram anonimizados.

## Problema
O acompanhamento era feito em planilhas e enviado por print para a gestão: manual, sem histórico visual e sujeito a erro de cálculo.

## Solução
- **KPIs do dia**: eficiência, programados, concluídos, pendentes, no-show, D-2 e D-3
- **Quebra por transportadora** com comparação à média do mês (acima/abaixo calculado automaticamente)
- **Gráficos em SVG puro** (linha de eficiência, barras de no-show) com tooltip, sem Chart.js, funcionando em ambientes que bloqueiam scripts externos
- **Histórico mensal** editável e persistência local (`localStorage`)
- **Exportar HTML atualizado** para compartilhar o estado com outras pessoas

## Antes e depois
| Antes | Depois |
|---|---|
| ![Antes](docs/antes.png) | ![Depois](docs/depois.png) |

Detalhes e linha do tempo em [docs/EVOLUCAO.md](docs/EVOLUCAO.md).

## Como usar
Abra o `index.html` no navegador. Edite os campos do dia, salve e baixe o HTML atualizado para compartilhar.

## Métricas
- Eficiência = concluídos ÷ programados
- D-2 / D-3 = veículos há mais de 1 / 3 dias na unidade
- FOB = retirada pelo cliente

## Próximos passos
Power BI com refresh agendado a partir de uma tabela Excel (`Data, Transportadora, Programado, Concluído, Pendente, No-Show, D-2, D-3`) e e-mail diário via Power Automate.

## Stack
HTML · CSS · JavaScript · SVG
