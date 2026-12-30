<div align="center">

<h1>DevSweep</h1>

<p>Encontra pastas <code>target/</code>, <code>node_modules/</code>, <code>.venv/</code> e outros caches de build espalhados pelos seus projetos e manda para a Lixeira.</p>

<p>
  <img src="https://img.shields.io/badge/Rust-2024-181717?style=flat-square&logo=rust&logoColor=white" alt="Rust 2024">
  <img src="https://img.shields.io/badge/plataforma-Windows%2010%2F11-24292e?style=flat-square" alt="Windows 10/11">
  <a href="https://github.com/Gabriel-Cerqueira/rusthub/blob/main/LICENSE"><img src="https://img.shields.io/badge/licen%C3%A7a-MIT-181717?style=flat-square" alt="Licença MIT"></a>
</p>

<p>
  <a href="#uso-rapido">Uso rápido</a> ·
  <a href="#ecossistemas">Ecossistemas</a> ·
  <a href="#como-evita-acidentes">Segurança</a> ·
  <a href="#atalhos-e-flags">Atalhos e flags</a>
</p>

</div>

> [!NOTE]
> O DevSweep agora também faz parte do **[RustHub](https://github.com/Gabriel-Cerqueira/rusthub)** (como `rusthub sweep` e na aba `F3`). O binário standalone `devsweep.exe` continua disponível via `--features standalone`.

<p align="center">
  <img src="assets/devsweep-demo.gif" width="760" alt="Interface de terminal do DevSweep listando e limpando caches de projetos">
</p>

---

## Por que eu fiz isso

Depois de alguns meses testando projetos em Rust, Node, Python e Java, o SSD simplesmente ficava lotado de dependências. Consegui perceber mais claramente quando eu utilizei o WizTree para inspecionar meu PC

Em vez de ficar abrindo pasta por pasta apagando coisa, fiz o DevSweep para mostrar tudo ordenado por tamanho e idade e limpar sem esforço.

---

## Uso rápido

```powershell
# Abrir o painel interativo na pasta atual (ou em outra pasta)
devsweep
devsweep tui C:\projetos

# Ver o que dá para recuperar sem apagar nada
devsweep scan C:\projetos

# Simular a limpeza antes de confirmar
devsweep clean C:\projetos --dry-run
```

No meu próprio repositório `rusthub`, `devsweep scan . --json` encontrou o `target/` (1,7 GB, 4.700 arquivos) em **1,1s**.

---

## Ecossistemas

| Ecossistema | Pastas detectadas |
| :--- | :--- |
| Rust | `target/` |
| Node.js / Web | `node_modules/`, `.next/`, `.nuxt/`, `.turbo/`, `.svelte-kit/`, `.astro/`, `.dist/`, `.output/` |
| Python | `.venv/`, `venv/`, `env/`, `__pycache__/`, `.pytest_cache/`, `.mypy_cache/`, `.ruff_cache/`, `.coverage` |
| Java / Gradle / Maven | `build/`, `.gradle/`, `out/`, `target/` |
| .NET / C# | `bin/`, `obj/` |
| C / C++ / CMake | `build/`, `cmake-build-debug/`, `cmake-build-release/`, `out/`, `bin/` |
| Flutter / Dart | `.dart_tool/`, `build/` |
| Elixir | `_build/`, `deps/` |
| PHP / Composer | `vendor/` |

---

## Como evita acidentes

- **Lixeira por padrão:** nada some de vez a menos que você passe `--permanent` (ou escolha isso no modal).
- **Só apaga pasta conhecida:** apenas os nomes listados acima passam na validação. `src/`, documentos e a própria pasta raiz do projeto são bloqueados.
- **Não segue links/atalhos:** symlinks e junctions são ignorados na varredura e bloqueados na exclusão (lógica compartilhada em `rusthub-fs`).

---

## Atalhos e flags

<details>
<summary><strong>Ver atalhos da TUI e opções extras da CLI</strong></summary>

<br>

**Atalhos da TUI (`?` abre na tela):**

| Tecla | Ação |
| :--- | :--- |
| `Up` / `Down` ou `j` / `k` | Mover seleção |
| `Space` / `a` | Marcar item / marcar ou desmarcar todos |
| `d` / `Delete` | Abrir confirmação de limpeza |
| `s` | Trocar ordenação (Tamanho, Idade, Nome, Tipo) |
| `f` | Filtrar por ecossistema (todos os 9) |
| `/` | Buscar em tempo real |
| `r` | Varrer de novo |
| `Esc` / `q` | Limpar busca ou voltar ao Hub / sair |

**Flags úteis da CLI:**

```powershell
# Apenas projetos Node ou JSON para scripts
devsweep scan C:\projetos --type node
devsweep scan C:\projetos --json

# Só limpar caches parados há mais de 30 dias
devsweep clean C:\projetos --older-than 30 --yes

# Apagar direto, sem passar pela Lixeira
devsweep clean C:\projetos --type rust --permanent --yes
```

**Compilar sozinho a partir do RustHub:**

```powershell
cargo build --release -p devsweep --features standalone
```

</details>

---

## Limitações

- Focado e testado no Windows 10/11 (integração com Lixeira usa `trash`).
- Arquivos travados por algum editor/compilador aberto falham individualmente e são reportados no final sem interromper o resto.

---

<p align="center">
  <sub>Feito por <a href="https://github.com/Gabriel-Cerqueira">Gabriel Cerqueira</a> · Licença MIT</sub>
</p>
