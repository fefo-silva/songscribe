# 🎵 SongScribe — Documento de Visão do Produto e Especificação Técnica

**Aplicação para Avaliação e Crítica Musical**  
**Versão:** 2.0 • **Ano:** 2026  
**Stack Principal:** Angular 18 (SPA) • Laravel 12 (API RESTful) • PostgreSQL • Spotify Web API

---

## 1. Visão Geral do Projeto

### 1.1 O que é o SongScribe?
O SongScribe é uma plataforma web onde os usuários utilizam um espaço dedicado para compartilhar análises, notas e críticas sobre álbuns, canções e clipes musicais dos mais variados artistas nacionais e internacionais.

Cada avaliação consiste em uma nota de 1 a 5 acompanhada de um comentário opcional. A plataforma integra-se à Spotify Web API para busca automática de catálogo, preenchimento de metadados e prévias de áudio.

### 1.2 Problema que Resolve
Auxilia entusiastas de música a registrar suas impressões auditivas, organizar seu histórico de audição e descobrir novas faixas e artistas através de opiniões da comunidade[cite: 1].

### 1.3 Público-Alvo
* Críticos amadores e apreciadores de música que desejam catalogar e compartilhar avaliações[cite: 1].
* Usuários casuais em busca de opiniões e referências antes de ouvir novos lançamentos[cite: 1].

### 1.4 Arquitetura e Tecnologias

| Camada / Serviço | Tecnologia | Finalidade |
| :--- | :--- | :--- |
| **Front-end** | Angular 20 | Single Page Application (SPA) reativa com Standalone Components, Signals e Tailwind CSS |
| **Back-end** | Laravel 13 | API RESTful pura (controllers, form requests, policies e services) |
| **Linguagem Base** | PHP 8.8+ | Execução do framework back-end |
| **Banco de Dados** | PostgreSQL 17 | Armazenamento relacional com suporte a consultas JSONB e integridade referencial |
| **API Externa** | Spotify Web API | Automação do catálogo de artistas, álbuns, faixas e capas |
| **Autenticação** | Laravel Sanctum | Autenticação stateless via tokens/cookies de sessão para SPA |
| **Identidade Visual** | Peach Pop Theme | Interface moderna, jovem e colorida (tons de Pêssego `#FFB38A`, Coral `#FF7E67` e Chocolate `#1A1513`) |

---

## 2. Escopo do Produto

### 2.1 MVP (Minimum Viable Product)

* **Autenticação & Contas:**
  * Cadastro de novos usuários (`name`, `username`, `email`, `password`)[cite: 1].
  * Login, logout e geração de token de sessão[cite: 1].
  * Proteção de rotas autenticadas no front-end (Guards) e back-end (Sanctum)[cite: 1].

* **Catálogo & Integração Spotify:**
  * Busca em tempo real de artistas, álbuns e faixas consumindo o proxy interno da API do Spotify.
  * Estratégia *Search & Upsert*: persistência automática dos metadados no banco local no momento da avaliação.
  * Visualização de detalhes do artista com álbuns e faixas vinculadas[cite: 1].

* **Avaliações (Reviews Polimórficas):**
  * Avaliar álbuns com nota (1 a 5) e comentário textual opcional[cite: 1].
  * Avaliar músicas com nota (1 a 5) e comentário textual opcional[cite: 1].
  * Edição e exclusão da própria avaliação[cite: 1].
  * Listagem pública de avaliações por item musical[cite: 1].

* **Perfil do Usuário:**
  * Visualização do histórico pessoal de críticas e estatísticas de notas[cite: 1].
  * Atualização de biografia, nome e credenciais de acesso[cite: 1].

### 2.2 Backlog (Funcionalidades Futuras)
* Sistema de curtidas (`likes`) e comentários diretos nas avaliações[cite: 1].
* Criação e compartilhamento de playlists de faixas favoritas[cite: 1].
* Avaliação de clipes musicais (`music_videos`) integrados ao YouTube[cite: 1].
* Feed social com atividade dos usuários seguidos[cite: 1].
* Filtros avançados de avaliações por nota, data e gênero musical[cite: 1].

---

## 3. Integração com Spotify API

* **Fluxo de Autenticação:** `Client Credentials Flow` via chamada `POST https://accounts.spotify.com/api/token`.
* **Gerenciamento de Credenciais:** `SPOTIFY_CLIENT_ID` e `SPOTIFY_CLIENT_SECRET` configurados no `.env` do Laravel e consumidos por `app/Services/SpotifyService.php`.
* **Caching de Token:** O token de acesso retornado pelo Spotify é persistido no cache do Laravel (`Cache::remember`) por 3500 segundos.

---

## 4. Estrutura do Monorepo

```text
songscribe/
├── docs/
│   ├── product-vision.md
│   ├── database-schema.md
│   └── api-contracts.md
├── web-songscribe-backend/                  # API Laravel 13
│   ├── app/
│   │   ├── Http/Controllers/Api/
│   │   ├── Http/Requests/
│   │   ├── Models/
│   │   ├── Policies/
│   │   └── Services/
│   ├── database/
│   │   ├── migrations/
│   │   └── seeders/
│   └── routes/
│       └── api.php
├── web-songscribe-frontend/                 # SPA Angular 20
│   ├── src/
│   │   ├── app/
│   │   │   ├── components/
│   │   │   ├── pages/
│   │   │   ├── services/
│   │   │   └── guards/
│   │   └── styles.css
│   ├── tailwind.config.js
│   └── angular.json
├── AGENTS.md                 # Instruções de contexto para o Antigravity
└── README.md