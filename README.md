# Painel de Expedição — acompanhamento diário de transportadoras
 
Dashboard em HTML puro (sem dependências, sem backend) para acompanhar a eficiência diária de expedição por transportadora: programados, concluídos, pendentes, no-show e veículos retidos no pátio (D-2 / D-3).
 
> **Os dados deste repositório são fictícios.** Nomes de empresa e transportadoras foram anonimizados.
 
## Problema
O acompanhamento era feito em Excel, com uma aba por dia. As linhas por transportadora eram digitadas e só o total usava fórmulas. O resultado saía como print no Teams para o gestor e o time: só o dia, sem histórico do mês, sem média e sem alertas.
 
## Solução
- **KPIs do dia**: eficiência, programados, concluídos, pendentes, no-show, D-2 e D-3
- **Quebra por transportadora** com comparação à média do mês (acima/abaixo calculado automaticamente)
- **Gráficos em SVG puro** (linha de eficiência, barras de no-show) com tooltip, sem Chart.js, funcionando em ambientes que bloqueiam scripts externos
- **Histórico mensal** editável e persistência local (`localStorage`)
- **Exportar HTML atualizado** para compartilhar o estado com outras pessoas
 
## Resultado
Mesmo tempo para montar o relatório (cerca de 6 minutos), com muito mais informação: histórico do mês num só lugar, média do mês, dias acima e abaixo da média e alertas de D-2 e D-3. O ganho foi de visibilidade, não de tempo.
 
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
 
## Stack
HTML · CSS · JavaScript · SVG
 
## Status
Projeto encerrado: foi desenvolvido durante um estágio e reconstruído aqui com dados fictícios para documentação.
 
