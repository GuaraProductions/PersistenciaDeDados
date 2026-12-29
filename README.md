# Persistência de Dados no Godot

> Repositório com os exemplos práticos da série sobre **Persistência de Dados na Godot Engine**, cobrindo `ConfigFile`, `JSON`, `Resource`, CRUD binário genérico e `SQLite`.

**Versão do Godot:** Godot 4.8

![Exemplo de placar com ConfigFile](docs/media/leaderboard-config.png)

## O que você vai encontrar aqui

O projeto é organizado por técnica de persistência, com cenas independentes prontas para abrir e testar no editor:

- **[`config_file/`](config_file/) — `ConfigFile`:**
  - [`Exemplo1/exemplo-config.tscn`](config_file/Exemplo1/exemplo-config.tscn) ([script](config_file/Exemplo1/exemplo_config.gd)): formulário simples (Nome, Vida, Ataque) com botões **Salvar** e **Carregar**.
  - [`Exemplo2/ExemploLeaderboard.tscn`](config_file/Exemplo2/ExemploLeaderboard.tscn) ([script](config_file/Exemplo2/exemplo_leaderboard.gd)): placar (leaderboard) persistido em arquivo de configuração.
- **[`json/`](json/) — `JSON`:**
  - [`exemplo-json.tscn`](json/exemplo-json.tscn) ([script](json/exemplo_json.gd)) *(cena principal)*: serialização e desserialização de dados em formato JSON.
- **[`resource/`](resource/) — `Resource`:**
  - [`Exemplo1`](resource/Exemplo1/) a [`Exemplo6`](resource/Exemplo6/): criação de recursos customizados ([`DadosPersonagem`](resource/Exemplo1/DadosPersonagem.gd), [`DadosPessoa`](resource/Exemplo4/DadosPessoa.gd), [`Carro`](resource/Exemplo3/Carro.gd), recursos aninhados [`RecursoPrincipal`](resource/Exemplo6/RecursoPrincipal.gd)/[`RecursoFilho`](resource/Exemplo6/RecursoFilho.gd)) e salvamento `.tres`/`.res`.
  - [`GerenciamentoDeEstado/`](resource/GerenciamentoDeEstado/): compartilhamento e persistência de estado entre [`Player`](resource/GerenciamentoDeEstado/Player/), [`Fase`](resource/GerenciamentoDeEstado/Fase/) e [`HUD`](resource/GerenciamentoDeEstado/HUD/) usando `Resource`.
- **[`crud/`](crud/) — CRUD Binário Genérico:**
  - [`CrudTeste.tscn`](crud/CrudTeste.tscn) e [`teste_generico.tscn`](crud/teste_generico.tscn): implementação de [`BinarioCRUD`](crud/crud.gd) com entidades salváveis ([`ItemSalvavel`](crud/ItemSalvavel.gd), [`PersonagemSalvavel`](crud/PersonagemSalvavel.gd)).
- **[`sql/`](sql/) — SQLite (via `godot-sqlite`):**
  - [`MinimalistSQL.tscn`](sql/MinimalistSQL.tscn) ([script](sql/MinimalistSQL.gd)) e [`AppSQL/Main.tscn`](sql/AppSQL/Main.tscn) ([controller](sql/AppSQL/SQLController.gd)): exemplos de banco de dados SQLite local.
  - *Nota:* os binários nativos do plugin `addons/godot-sqlite/bin/` não são versionados no repositório; para rodar as cenas de [`sql/`](sql/), instale o plugin **Godot-SQLite** pela **AssetLib** do Godot.

## Capturas de tela

| Salvar / Carregar (`ConfigFile`) | Gerenciamento de Estado (`Resource`) |
|---|---|
| ![Exemplo ConfigFile](docs/media/exemplo-config.png) | ![Gerenciamento de Estado](docs/media/gerenciamento-estado.png) |

## Como executar

1. Clone o repositório:
   ```bash
   git clone https://github.com/GuaraProductions/PersistenciaDeDados.git
   ```
2. Abra o **Godot 4.8**, clique em **Importar** e selecione o arquivo [`project.godot`](project.godot).
3. Pressione `F5` para rodar a cena principal ([`json/exemplo-json.tscn`](json/exemplo-json.tscn)) ou abra qualquer cena de exemplo acima e pressione `F6` para executá-la individualmente.

## Licença

Consulte o arquivo [LICENSE](LICENSE) para mais detalhes.
