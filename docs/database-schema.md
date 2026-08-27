## 1. Modelo de Dados (PostgreSQL)

### 1.1 Diagrama de Entidades

* `users` 1 ── N `reviews`[cite: 1]
* `artists` 1 ── N `albums`[cite: 1]
* `artists` 1 ── N `music_videos`[cite: 1]
* `albums` 1 ── N `songs`[cite: 1]
* `songs` 1 ── N `music_videos`[cite: 1]
* `reviews` N ── 1 (`albums` | `songs` | `music_videos`) via Polimorfismo[cite: 1]

### 1.2 Estrutura das Tabelas

#### `users`
| Campo | Tipo | Restrições | Descrição |
| :--- | :--- | :--- | :--- |
| `id` | BIGSERIAL | PRIMARY KEY | Identificador único[cite: 1] |
| `name` | VARCHAR(255) | NOT NULL | Nome completo do usuário[cite: 1] |
| `username` | VARCHAR(100) | NOT NULL, UNIQUE | Identificador social `@username`[cite: 1] |
| `email` | VARCHAR(255) | NOT NULL, UNIQUE | E-mail de login[cite: 1] |
| `password` | VARCHAR(255) | NOT NULL | Hash seguro da senha[cite: 1] |
| `bio` | TEXT | NULLABLE | Descrição pessoal do perfil |
| `is_admin` | BOOLEAN | DEFAULT FALSE | Flag de acesso administrativo[cite: 1] |
| `created_at` | TIMESTAMPTZ | NOT NULL | Data de criação |
| `updated_at` | TIMESTAMPTZ | NOT NULL | Data de atualização |

#### `artists`
| Campo | Tipo | Restrições | Descrição |
| :--- | :--- | :--- | :--- |
| `id` | BIGSERIAL | PRIMARY KEY | Identificador único[cite: 1] |
| `spotify_id` | VARCHAR(255) | NULLABLE, UNIQUE | ID oficial do artista no Spotify |
| `name` | VARCHAR(255) | NOT NULL | Nome do artista ou banda[cite: 1] |
| `bio` | TEXT | NULLABLE | Biografia descritiva[cite: 1] |
| `genres` | VARCHAR(255)[] | NULLABLE | Array de gêneros musicais[cite: 1] |
| `image_url` | TEXT | NULLABLE | URL da foto oficial do artista[cite: 1] |
| `created_at` | TIMESTAMPTZ | NOT NULL | Data de criação |
| `updated_at` | TIMESTAMPTZ | NOT NULL | Data de atualização |

#### `albums`
| Campo | Tipo | Restrições | Descrição |
| :--- | :--- | :--- | :--- |
| `id` | BIGSERIAL | PRIMARY KEY | Identificador único[cite: 1] |
| `artist_id` | BIGINT | NOT NULL, FK `artists.id` | Chave estrangeira do artista[cite: 1] |
| `spotify_id` | VARCHAR(255) | NULLABLE, UNIQUE | ID oficial do álbum no Spotify |
| `title` | VARCHAR(255) | NOT NULL | Título da obra[cite: 1] |
| `release_year` | INT | NULLABLE | Ano de lançamento[cite: 1] |
| `genres` | VARCHAR(255)[] | NULLABLE | Array de gêneros do álbum[cite: 1] |
| `cover_url` | TEXT | NULLABLE | URL da arte da capa[cite: 1] |
| `created_at` | TIMESTAMPTZ | NOT NULL | Data de criação |
| `updated_at` | TIMESTAMPTZ | NOT NULL | Data de atualização |

#### `songs`
| Campo | Tipo | Restrições | Descrição |
| :--- | :--- | :--- | :--- |
| `id` | BIGSERIAL | PRIMARY KEY | Identificador único[cite: 1] |
| `album_id` | BIGINT | NOT NULL, FK `albums.id` | Chave estrangeira do álbum[cite: 1] |
| `spotify_id` | VARCHAR(255) | NULLABLE, UNIQUE | ID oficial da faixa no Spotify |
| `title` | VARCHAR(255) | NOT NULL | Título da canção[cite: 1] |
| `duration_seconds`| INT | NOT NULL | Duração da faixa em segundos[cite: 1] |
| `track_number` | INT | NOT NULL | Número de ordem da faixa no álbum[cite: 1] |
| `preview_url` | TEXT | NULLABLE | Link da prévia de áudio de 30 segundos |
| `created_at` | TIMESTAMPTZ | NOT NULL | Data de criação |
| `updated_at` | TIMESTAMPTZ | NOT NULL | Data de atualização |

#### `music_videos`
| Campo | Tipo | Restrições | Descrição |
| :--- | :--- | :--- | :--- |
| `id` | BIGSERIAL | PRIMARY KEY | Identificador único[cite: 1] |
| `artist_id` | BIGINT | NOT NULL, FK `artists.id` | Chave estrangeira do artista[cite: 1] |
| `song_id` | BIGINT | NULLABLE, FK `songs.id` | Chave estrangeira da canção (opcional)[cite: 1] |
| `title` | VARCHAR(255) | NOT NULL | Título do videoclipe[cite: 1] |
| `youtube_url` | TEXT | NOT NULL | URL completa do vídeo no YouTube[cite: 1] |
| `created_at` | TIMESTAMPTZ | NOT NULL | Data de criação |
| `updated_at` | TIMESTAMPTZ | NOT NULL | Data de atualização |

#### `reviews`
| Campo | Tipo | Restrições | Descrição |
| :--- | :--- | :--- | :--- |
| `id` | BIGSERIAL | PRIMARY KEY | Identificador único[cite: 1] |
| `user_id` | BIGINT | NOT NULL, FK `users.id` | Chave estrangeira do autor da crítica[cite: 1] |
| `reviewable_type` | VARCHAR(255) | NOT NULL | Nome do Model (`App\Models\Album`, `Song`, etc.)[cite: 1] |
| `reviewable_id` | BIGINT | NOT NULL | ID da entidade avaliada[cite: 1] |
| `rating` | SMALLINT | NOT NULL, CHECK (1 a 5) | Nota numérica inteira de 1 a 5[cite: 1] |
| `comment` | TEXT | NULLABLE | Justificativa ou crítica textual[cite: 1] |
| `created_at` | TIMESTAMPTZ | NOT NULL | Data da publicação |
| `updated_at` | TIMESTAMPTZ | NOT NULL | Data de edição |

---