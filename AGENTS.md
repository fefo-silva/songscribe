# Diretrizes do Projeto Songscribe

- **Arquitetura:** Três Camadas (Angular 20 Frontend, Laravel 13 Backend API, PostgreSQL).
- **Escopo:** Siga estritamente as regras descritas na pasta `/docs`.
- **Backend Guidelines:**
  - Controllers enxutos; validações exclusivamente via Form Requests.
  - Eloquent ORM com migrations descritivas.
  - Relacionamentos polimórficos na tabela `reviews` (Album, Song, MusicVideo).
  - Integrações com Spotify devem passar por `app/Services/SpotifyService.php`.
- **Frontend Guidelines:**
  - Angular 20 Standalone Components, Signals e Tailwind CSS.
  - Identidade visual Peach Pop (tons pêssego/coral).

## Diretrizes de Git e Commits

- Utilize o padrão **Conventional Commits** em português (ou inglês) no formato: `<tipo>(<escopo>): <descrição no imperativo>`[cite: 1].
- **Tipos permitidos:**
  - `feat:` Nova funcionalidade (ex: criação de migration, service ou tela)[cite: 1]
  - `fix:` Correção de bug ou validação incorreta[cite: 1]
  - `docs:` Alterações na documentação (`/docs`, `README.md`)[cite: 1]
  - `refactor:` Refatoração de código sem alterar regra de negócio[cite: 1]
  - `test:` Adição ou ajuste de testes automatizados
  - `chore:` Tarefas de manutenção, setup, dependências ou build[cite: 1]
- **Escopos comuns no Songscribe:** `backend`, `frontend`, `auth`, `spotify`, `database`, `reviews`[cite: 1].
- **Exemplos válidos:**
  - `feat(spotify): implementa cliente http para busca de artistas`
  - `fix(auth): corrige validação de senha no registro`[cite: 1]
  - `docs(schema): atualiza diagrama de relacionamentos no database-schema.md`[cite: 1]