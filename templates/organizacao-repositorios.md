# Organização dos Repositórios — PROJECT JOHAN LIEBERT

Este documento define as convenções para que todos os repositórios de `johanliebert-dev` pareçam desenhados pela mesma mão: nomes previsíveis, descrições no mesmo formato, estrutura de diretórios coerente e READMEs com a mesma identidade visual.

---

## 1. Convenção de nomes

Formato geral: **`prefixo-tema`** em kebab-case, sem acentos, sem abreviações ambíguas.

| Prefixo | Quando usar | Exemplos |
| --- | --- | --- |
| `estudo-` | Repositórios de aprendizado e anotações técnicas | `estudo-python-fundamentos`, `estudo-algoritmos` |
| `ferramenta-` | Scripts e utilitários que resolvem um problema específico | `ferramenta-organizador-arquivos` |
| `app-` | Aplicações web completas com interface | `app-lista-leitura` |
| `jogo-` | Protótipos e jogos | `jogo-ecos-escrita` |
| `lib-` | Bibliotecas reutilizáveis extraídas de projetos | `lib-validador-cpf` |
| `portfolio` | O próprio perfil/coleção de trabalhos | `portfolio` |

Regras:

1. Máximo de três palavras após o prefixo.
2. Nada de números de versão no nome, nada de `test2`, `final-final`.
3. O prefixo já comunica o tipo — a descrição comunica o assunto.

## 2. Formato das descrições

Toda descrição de repositório segue o mesmo molde, em português:

```text
<prefeito o que é> — <stack principal> · <estado atual>
```

Exemplos reais (preencha com seus projetos verdadeiros):

- `Organizador de arquivos em Python — CLI · protótipo`
- `Agenda de leitura com React e Next.js · em construção`
- `Anotações de estudo de algoritmos · contínuo`

O estado no final (`protótipo`, `em construção`, `estável`, `arquivado`) evita que um visitante espere mais do que existe.

## 3. Topics padrão (GitHub Topics)

Escolha de **3 a 6 topics** por repositório, nesta ordem de prioridade:

1. Linguagem: `python`, `typescript`, `javascript`…
2. Tipo: `cli`, `web-app`, `game`, `study-notes`, `library`
3. Domínio: `ui-design`, `sql`, `linux`, `automation`…

## 4. Estrutura de diretórios padrão

```text
<nome-do-repo>/
├── src/                  # código-fonte (ou pasta equivalente da stack)
├── docs/                 # apenas se houver documentação além do README
├── tests/                # apenas se houver testes
├── .gitignore            # adaptado à stack (Python: venv/, __pycache__/; Node: node_modules/)
├── LICENSE               # escolha uma licença real e mantenha o texto integral
└── README.md             # gerado a partir de templates/README-REPOSITORIO.md
```

Princípios:

1. **Comece pequeno de verdade** — um repo vazio com README bem escrito vale mais do que pastas fantasmas (`src/` sem código).
2. Nunca versione `node_modules/`, `venv/`, `.env` ou builds gerados.
3. `.env.example` versionado com as chaves esperadas (sem valores) quando houver configuração.

## 5. README — identidade visual consistente

Todo README de repositório usa o template `templates/README-REPOSITORIO.md`, que garante:

- **Emblema JL** no topo (carregado do repositório do perfil via URL raw).
- **Divisor de diamante** entre blocos (mesmo SVG, coerência entre temas claro/escuro).
- **Badges na mesma paleta** do perfil: `labelColor=171B25`, `color=343B49`, `logoColor=F0EEE9`, `style=flat-square`.
- Seções na ordem: Visão geral → Demonstração → Instalação → Uso → Estrutura → Tecnologias → Roadmap → Licença.

Regra de ouro: um README responde, na ordem, *o que é, como vejo, como rodo, como uso, como é por dentro, o que ainda falta*.

## 6. Badges personalizados — receita

Os badges do kit usam o serviço shields.io com a paleta fixa do projeto:

```text
https://img.shields.io/badge/<RÓTULO>-343B49?style=flat-square&logo=<slug>&logoColor=F0EEE9&labelColor=171B25
```

- `<RÓTULO>`: nome da tecnologia ou estado (use `%20` para espaços, `--` para hífen).
- `<slug>`: nome do ícone no Simple Icons (`python`, `react`, `nextdotjs`, `nodedotjs`, `git`, `github`, `linux`, `css3`, `html5`, `typescript`, `javascript`, `gmail`, `linkedin`).
- Badges informativos dinâmicos (build, issues, linguagem dominante) usam os endpoints padrão do shields (`/badge/<dependências>/<desejado>`) sempre com a mesma paleta acima.

## 7. Categorias fixas no perfil

O perfil mostra os repositórios mais relevantes primeiro (GitHub permite fixar até 6). Ordem sugerida para os fixados:

1. 2–3 projetos `app-` ou `ferramenta-` mais completos.
2. 1–2 `estudo-` com README exemplar (prova de método).
3. 1 `jogo-` ou experimento com personalidade.

## 8. O que este plano NÃO faz

- Não cria projetos fictícios para encher a vitrine.
- Não arquiva ou renomeia nada sem decisão sua, repositório por repositório.
- Não promete cronograma — os estados na descrição dizem a verdade atual.
