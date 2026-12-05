# Guia de Implementação — PROJECT JOHAN LIEBERT

Este guia monta o perfil `github.com/johanliebert-dev` do zero, passo a passo, usando os arquivos deste kit. Cada etapa explica **o que fazer, onde e por quê**. Nenhuma etapa modifica ou exclui repositórios existentes sem sua decisão explícita.

---

## Antes de começar — o que é cada arquivo do kit

```text
project-johan-liebert/
├── guia-de-implementacao.md          ← este guia
├── profile/
│   └── README.md                     ← README do perfil (repo especial johanliebert-dev)
├── templates/
│   ├── README-REPOSITORIO.md         ← molde de README para cada projeto
│   ├── organizacao-repositorios.md   ← convenções de nomes, descrições, topics e estrutura
│   └── workflow-snake.yml            ← GitHub Action que gera o gráfico de contribuições
└── assets/
    ├── avatar/avatar-johan.png       ← foto de perfil (1024×1024)
    ├── banner/banner-johan.png       ← banner cinematográfico do README (1472×736)
    ├── banner/banner-base.png        ← mesma arte SEM texto (para reuso)
    ├── arte/johan-janela.png         ← arte da seção "Sobre mim"
    ├── dividers/                     ← 4 divisores × 2 temas (claro/escuro)
    └── emblema/                      ← emblema JL × 2 temas
```

---

## Etapa 1 — Criar a conta e a identidade

1. Em `github.com/signup`, crie a conta com o username exato **`johanliebert-dev`** (usernames são únicos e permanentes — confira a ortografia antes de concluir).
2. Em **Settings → Public profile**:
   - **Name**: `Johan Liebert`
   - **Bio**: `Desenvolvedor de software — uma identidade, uma arquitetura, uma assinatura digital.` (ou a frase que preferir; o importante é manter o tom do kit)
   - **Location / Website**: opcionais — só preencha com informação real.
3. Em **Settings → Public profile → Profile picture**, envie `assets/avatar/avatar-johan.png`. O GitHub recorta em círculo: o retrato foi gerado com o rosto centralizado justamente para sobreviver a esse recorte.
4. Em **Settings → Appearance**, escolha o tema **Dark (Default dark)**. Todo o kit foi projetado primeiro para o tema escuro; os SVGs têm variante para o tema claro, mas a experiência completa é no escuro.

## Etapa 2 — Criar o repositório especial do perfil

1. Em `github.com/new`, crie um repositório novo:
   - **Repository name**: `johanliebert-dev` (igual ao username — é o que faz o README aparecer no perfil)
   - **Visibilidade**: Public
   - Marque **Add a README file** (facilita o primeiro edit pela web)
2. O caminho final do perfil será: `johanliebert-dev/johanliebert-dev`.

## Etapa 3 — Subir os assets

O README usa caminhos **relativos** (`assets/banner/banner-johan.png`), que funcionam nativamente em READMEs do GitHub desde que os arquivos existam no próprio repositório.

**Pela web (mais simples):**
1. Abra `github.com/johanliebert-dev/johanliebert-dev`.
2. **Add file → Upload files**.
3. Arraste a pasta `assets/` **com a estrutura interna preservada** (avatar/, banner/, arte/, dividers/, emblema/) e faça o commit com a mensagem `assets: identidade visual do PROJECT JOHAN LIEBERT`.

**Ou por linha de comando:**

```bash
git clone https://github.com/johanliebert-dev/johanliebert-dev.git
cd johanliebert-dev
cp -r /caminho/do/kit/assets .
git add assets
git commit -m "assets: identidade visual do PROJECT JOHAN LIEBERT"
git push
```

## Etapa 4 — Publicar o README do perfil

1. Abra o `README.md` criado na Etapa 2, clique no lápis (editar).
2. Apague todo o conteúdo e cole o conteúdo integral de `profile/README.md`.
3. Commit com a mensagem `readme: apresentação cinematográfica do perfil`.

A partir daí o perfil já exibe: banner, nome, GIF do Tenor, divisores, arsenal, estatísticas e contatos. **As duas únicas coisas que ainda não vão funcionar: os contatos (placeholders) e o gráfico da serpentinha (Etapa 6).**

## Etapa 5 — Preencher os placeholders obrigatórios

Abra o README em edição e localize os dois blocos marcados com `<!-- SUBSTITUA ... -->`:

1. **Contatos**: troque `SEU_EMAIL_AQUI` no link `mailto:` e `SEU_USUARIO_AQUI` no link do LinkedIn pelos seus dados reais — ou apague os badges que não usar.
2. **Projetos em destaque**: os cards estão com o título `Nome do projeto — *em breve*`. Assim que você tiver repositórios reais, substitua título, descrição, tags e links. **Nunca publique um card apontando para projeto que não existe** — a seção honesta com "em breve" é intencional.

## Etapa 6 — Gráfico de contribuições (a serpentinha)

1. No repositório do perfil, crie o arquivo `.github/workflows/snake.yml` (**Add file → Create new file**, digite o caminho completo com as pastas).
2. Cole o conteúdo de `templates/workflow-snake.yml` e faça o commit.
3. Vá na aba **Actions → Snake — gráfico de contribuições → Run workflow** e execute manualmente a primeira vez.
4. A Action gera os dois SVGs (tema claro e escuro, na paleta do projeto) e os publica no branch `output`. O README já aponta para lá.
5. Na primeira vez, a execução pedirá permissão de workflow — o GitHub mostra um botão ("I understand my workflows, go ahead and enable them") — confirme.

Depois disso o gráfico atualiza sozinho, uma vez por dia (cron configurado).

## Etapa 7 — Padronizar os repositórios de projeto

Para **cada** novo repositório, siga `templates/organizacao-repositorios.md`:

1. **Nome**: escolha o prefixo certo (`estudo-`, `ferramenta-`, `app-`, `jogo-`, `lib-`).
2. **Descrição**: formato `o que é — stack · estado atual`.
3. **Topics**: 3 a 6, começando pela linguagem.
4. **README**: copie `templates/README-REPOSITORIO.md` e preencha TODOS os campos entre `< >`. Os divisores e o emblema já apontam para o repo do perfil via URL raw — funcionam assim que a Etapa 3 estiver feita.
5. **Estrutura**: comece só com o que existe de verdade (`src/` só quando houver código).

Nos repositórios que você **já possui**, nada é alterado sem sua autorização (regra 8 do briefing): o plano da seção 7 do documento de organização serve de checklist de auditoria, repositório por repositório.

## Etapa 8 — Checklist de revisão antes de divulgar

- [ ] Username, nome público e avatar conferem com a identidade.
- [ ] Tema escuro ativo; README legível também no tema claro (os `<picture>` fazem a troca sozinhos).
- [ ] Nenhum `SEU_EMAIL_AQUI` / `SEU_USUARIO_AQUI` / card "em breve" apontando para link morto.
- [ ] Abra o perfil **no celular**: as imagens têm `width` em porcentagem ou valor pequeno; nada deve estourar a largura.
- [ ] Action da serpentinha rodou ao menos uma vez e o gráfico aparece.
- [ ] Descrições e estados dos repositórios são verdadeiros (regra 7 do briefing).

## Solução de problemas

| Sintoma | Causa provável | Correção |
| --- | --- | --- |
| Divisores/emblema quebrados em um repositório de projeto | Assets ainda não commitados no repo do perfil, ou branch diferente de `main` | Refaça a Etapa 3; confira se a URL raw usa `main` |
| Estatísticas mostram erro 404/logo que criou a conta | Os serviços externos (github-readme-stats, streak-stats, activity graph) têm cache frio para contas novas | Aguarde alguns minutos e recarregue; os dados aparecem conforme o cache aquece |
| Serpentinha não aparece | Workflow nunca rodou ou branch `output` não existe | Rode a Action manualmente (Etapa 6, item 3) |
| Imagens do README não atualizam | Cache do GitHub (Camo) para a URL antiga | Aguarde ou faça um commit vazio (`git commit --allow-empty`) |
| GIF do Tenor não carrega | URL de mídia alterada | Reabra a página do Tenor do GIF e copie o endereço direto do arquivo `.gif` |

## Compatibilidade e decisões de compatibilidade assumidas

- **Sem JavaScript, sem CSS inline**: o GitHub remove `style=` e `<script>` de READMEs; por isso todo o layout usa apenas `align`, `width` e `<picture>` — que o GitHub preserva.
- **Tema claro/escuro**: todos os divisores e as estatísticas têm par `<source>`/`<img>` com `prefers-color-scheme`; em celulares com tema do sistema, o README acompanha.
- **Larguras**: banner em `100%`, artes laterais em 260–280px, GIF em 280px — testado para caber em ~375px de viewport sem rolagem horizontal.
