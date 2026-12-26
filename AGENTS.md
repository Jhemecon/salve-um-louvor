schema: spec-driven

context: |
  Idioma: Escrever todos os artefatos, propostas, specs e tarefas em português (pt-BR).
  Domínio: Jogo web estilo "Save One Song" focado em louvores e música gospel brasileira.
  
  Referências de Inspiração (Mecânica e UX):
    - Save One Game (Edição Música): https://saveonegame.com/music
    - Save One Song (Save One Games): https://saveonegames.com/save-one-song
  
  Mecânicas de Referência a Considerar:
    - Escolha por período: O jogador seleciona 1 louvor por ano/rodada (recebendo um selo visual de "SALVO" e indo para a linha do tempo).
    - Opção de pular: Botão "Não conheço nenhum / Pular este ano" para que anos desconhecidos fiquem em branco sem travar o progresso.
    - Comparação comunitária: Após o clique, exibir barras/porcentagens mostrando quantos jogadores também salvaram aquele louvor.
    - Mata-mata final (Campeão Geral): Ao final das décadas, os louvores salvos disputam entre si por década até coroar o louvor favorito de todos os tempos.
    - Persistência local e compartilhamento: Salvar progresso no navegador sem exigir login e permitir gerar um resumo visual/link para desafiar amigos.

  Regra de negócio central (Progressão Dinâmica):
    - As rodadas seguem uma progressão histórica com quantidade dinâmica de músicas por período: 4 hinos clássicos pré-1970 (rodada única), 2 músicas em 1970–1974, 3 em 1975–1979, 4 em 1980–1984, 6 em 1985–1989 e 8 de 1990 em diante.
    - O schema e a interface não devem fixar um limite estático de faixas por rodada/ano.

  Stack & Integrações:
    - Front-end: React + Tailwind CSS (grade responsiva de cards para acomodar de 2 a 8 opções por rodada e gerenciamento de áudio único por vez)
    - Back-end: Node.js + Express (centralizando as consultas e atualizações de cache das APIs externas)
    - Banco de dados e Storage: PostgreSQL hospedado no Supabase (utilizando Supabase Storage como fallback para capas e prévias de áudio)
    - APIs Externas de Música: Deezer API (principal, sem API key) e iTunes Search API (fallback) para obtenção de capas de álbuns e prévias de áudio (30s)

rules:
  proposal:
    - Manter as propostas objetivas e sempre explicitar o que está fora de escopo
  tasks:
    - Quebrar as tarefas em etapas pequenas, atômicas e testáveis

operations:
  apply:
    guidance:
      - Validar as migrations e queries SQL no PostgreSQL (Supabase) antes de concluir a tarefa
      - Garantir que os endpoints Express retornem contratos JSON consistentes e tratem falhas ou expiração de links de áudio da Deezer
  archive:
    guidance:
      - Apresentar um resumo curto das mudanças implementadas antes de finalizar
