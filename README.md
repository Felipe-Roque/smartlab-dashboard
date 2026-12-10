# SmartLab Usinagem — perfis de uso dos alunos

Painel somente leitura com a análise do log do SmartLab Studio de usinagem (abr–nov/2026):
indicadores de uso por etapa e segmentação k-means (k = 4) dos alunos.

- Aba "Dados crus": colunas do CSV de entrada com um trecho real mascarado, exemplos da tabela aluno × etapa,
  uma linha por aluno e o log de eventos (sem login, logout, menus e confirmações
  repetidas), com filtros e exportação CSV. O log fica em `eventos.js` e só é baixado ao abrir a aba.
- Alunos anonimizados ("Aluno NNN", código aleatório). Nomes, e-mails e o perfil docente não são publicados.
- Datas exatas não são publicadas: cada evento traz o dia relativo ao primeiro evento do aluno e a hora do dia.
- Turma, curso, situação, etapa, passo e parâmetros técnicos das ações são mantidos.
- Modelos de predição de risco foram testados, mas ficaram fora do painel até haver mais dados.
- Mesmo template visual dos dashboards do Guia Virtual e do Laboratório Digital.

Os dados (`dados.js`) e `eventos.js` são gerados no repositório privado de análise por `analise/exportar_dashboard.py`.
