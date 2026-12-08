# Rancangan Struktur Database
## Struktur Tabel
### Tabel `courses`
| field         | type          | Default       |
| :---          | :---:         | ---:          |
| id            | int           | not null      |
| title         | varchar       | null          |
| description   | varchar       | null          |
| instructor    | varchar       | null          |
| thumbnail     | varchar       | null          |
| created_at    | time_stap     | time_stamp    |

### Tabel `lessons`
| field         | type          | Default       |
| :---          | :---:         | ---:          |
| id            | int           | not null      |
| title         | varchar       | null          |
| duration      | int           | 0             |
| video_url     | varchar       | null          |
| created_at    | time_stap     | time_stamp    |
| course_id     | int           | not null      |

Note:
- `duration` merujuk pada durasi video pembelajaran dalam satuan detik.

## ERD Preview
![Diagram Alur](erd.png)