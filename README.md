# SmartLab Usinagem — perfis de uso dos alunos

Painel somente leitura com a análise do log do SmartLab Studio de usinagem (abr–nov/2026):
indicadores de uso por etapa e segmentação k-means (k = 4) dos alunos.

- Só dados agregados: medianas por perfil, totais por curso e coordenadas PCA sem identificador.
- Nomes, e-mails e turmas individuais dos alunos não são publicados.
- Modelos de predição de risco foram testados, mas ficaram fora do painel até haver mais dados.
- Mesmo template visual dos dashboards do Guia Virtual e do Laboratório Digital.

Os dados (`dados.js`) são gerados no repositório privado de análise (`analise/features.py`,
`analise/clusters.py`).
