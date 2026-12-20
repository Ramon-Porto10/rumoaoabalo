# Rumo ao Abalo · Dashboard de CS2

Dashboard público de estatísticas e ranking de habilidade de um grupo de 21 jogadores de Counter-Strike 2 na Gamers Club, no ar em **rumoaoabalo.com.br**.

Projeto de ponta a ponta de **Ramon Porto**: coleta de dados, modelo de ranking, leitura das partidas, visualização e publicação automática, tudo construído com IA (Claude) e rotinas agendadas.

## O que o produto entrega

- **Ranking de habilidade (0 a 100)** com pesos por categoria (Swing, ADR, aberturas, trocas, clutch, entre outras), amostra pequena encolhida para a média do grupo e penalidades por inatividade, partida solo e partida sem pontos da plataforma.
- **Janela móvel de 3 meses** por jogador, no modelo das estatísticas da HLTV.
- **Aba Jogador no modelo de página de jogador profissional**: foto, rating, 7 atributos com 44 métricas, funções no time (TR e CT), horários, duplas, confrontos, MIX × grupo fechado × solo, armas, mapas e partidas.
- **Seleção da semana** (prancheta com os 5 melhores), **Montar MIX** (dois times equilibrados), **Comparativo** entre jogadores, **Conquistas**, **Recordes**, ranking de **baiter** e de **entregador**.
- **Armas**: impacto por arma, kills e mortes de todos com qualquer arma, onde cada um acerta.
- **Mapa de calor** de kills e mortes por mapa e **Análise** (lado TR × CT, economia, utilitária, bomba, duelos internos).
- **Ranking de spray** a partir da leitura bala a bala das partidas.
- Layout responsivo, com menu em app no celular.

## Como funciona

1. **Coleta incremental**: uma rotina agendada consulta a Gamers Club, descobre só as partidas novas e baixa os dados e os arquivos de cada partida.
2. **Leitura das partidas** em Python (`demoparser2`): kills, mortes, acertos, granadas, posições e round a round, com funções por lado calculadas a partir de geometria dos mapas.
3. **Modelo de ranking** e estatísticas em Python (pandas), com checagens automáticas (hashes, contagens, asserts) a cada atualização.
4. **Geração** do dashboard em HTML único e autocontido e de uma planilha Excel com fórmulas e pesos editáveis.
5. **Publicação automática**: agendamentos nos dias úteis (18h e 00h) e no fim de semana (12h, 18h e 00h) atualizam e republicam sem intervenção; sem partida nova, nada roda.
6. **Custo mínimo**: atualização normal em modelo leve; um modelo mais forte entra só quando algo quebra.

## Tecnologias

Python, pandas, demoparser2, JavaScript e HTML/CSS (sem framework), gráficos em SVG e Canvas, Playwright para testes visuais, openpyxl para o Excel, GitHub Pages para hospedagem, agendamentos com Claude.

## Papel

Concepção do produto, regras do ranking, desenho das telas e automação: Ramon Porto. Código gerado e mantido com apoio do Claude.

## Contato

Ramon Porto, assessor de investimentos e construtor de automações com IA para escritórios de assessoria.
