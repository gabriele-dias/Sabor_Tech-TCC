# Sabor Tech — Gestão inteligente

Sistema de gestão de restaurantes multiempresa (TCC): cadastro de empresa e
equipe, catálogo com receitas e custos, estoque com baixa automática, mesas e
comandas, fila da cozinha em Kanban com cronômetro, fechamento com pagamento,
indicadores e relatórios.

- **Python 3.13** (compatível com 3.12) · **Django 5.2 LTS** · **PostgreSQL** (Supabase) · psycopg 3
- Templates Django + HTML/CSS/JS próprios (sem frameworks de frontend)
- Autenticação e sessões do Django (o Supabase Auth **não** é usado)

Documentação complementar:

| Documento | Conteúdo |
|---|---|
| [docs/ARQUITETURA.md](docs/ARQUITETURA.md) | Módulos, camadas, multiempresa, concorrência, frontend, segurança |
| [docs/REGRAS_DE_NEGOCIO.md](docs/REGRAS_DE_NEGOCIO.md) | Todas as regras implementadas |
| [docs/MODELO_DE_DADOS.md](docs/MODELO_DE_DADOS.md) | Diagrama ER (Mermaid) e restrições |
| [docs/SUPABASE.md](docs/SUPABASE.md) | Instalação por migrations, por SQL manual e reconciliação |
| [sql/supabase/](sql/supabase/) | Arquivos SQL ordenados para o SQL Editor |

---

## 1. Estrutura

```
config/            settings, urls, wsgi/asgi
apps/
  core/            perfis, isolamento, permissões, validações, CSV, comando export_supabase_sql
  companies/       empresa, mesas, sequências, cadastro inicial
  accounts/        usuário (login por e-mail), funcionários, senha
  catalog/         categorias, alimentos, unidades, receitas e custos
  inventory/       saldos e movimentações de estoque
  orders/          cardápio, comandas, pedidos, cancelamentos, pagamento
  customers/       clientes e vínculo com as comandas
  kitchen/         fila da cozinha (Kanban) e desempenho da cozinha
  dashboard/       Home do gerente, painel de relatórios, lucratividade
templates/  static/css/app.css  static/js/app.js  static/fonts/ (DM Sans, Space Grotesk, Barlow Condensed — OFL)
sql/supabase/      SQL gerado a partir das migrations
scripts/           geração e verificação do SQL
docs/
```

## 2. Instalação local

Pré-requisitos: Python 3.12+ e um PostgreSQL acessível (Supabase ou local).

```bash
python3.13 -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env               # preencha os valores
```

Variáveis principais do `.env` (veja todas em `.env.example`):

| Variável | Uso |
|---|---|
| `DJANGO_SECRET_KEY` | Obrigatória com `DJANGO_DEBUG=false` |
| `DJANGO_DEBUG` | `true` só em desenvolvimento |
| `DJANGO_ALLOWED_HOSTS`, `DJANGO_CSRF_TRUSTED_ORIGINS` | Domínios aceitos |
| `DATABASE_URL` | URI do PostgreSQL (Supabase) |
| `DB_SSLMODE` | `require` no Supabase (ou `verify-full` + `DB_SSLROOTCERT`) |
| `SESSION_COOKIE_SECURE`, `CSRF_COOKIE_SECURE`, `SECURE_SSL_REDIRECT`, `SECURE_HSTS_SECONDS`, `DJANGO_BEHIND_PROXY` | HTTPS em produção |
| `KITCHEN_POLL_SECONDS` | Intervalo de atualização da fila (padrão 10) |

Desenvolvimento com PostgreSQL local (exemplo):

```
DJANGO_DEBUG=true
DATABASE_URL=postgresql://usuario:senha@localhost:5432/sabortech
DB_SSLMODE=disable
```

## 3. Banco de dados

**Caminho recomendado** — migrations (fonte de verdade do schema):

```bash
python manage.py migrate
psql "$DATABASE_URL" -v ON_ERROR_STOP=1 -f sql/supabase/95_seguranca_supabase.sql   # bloqueia as APIs do Supabase
```

**Caminho manual** — arquivos em `sql/supabase/` no SQL Editor, na ordem
indicada, seguido de `python manage.py migrate --check`. Passo a passo, schemas,
permissões e reconciliação do histórico: [docs/SUPABASE.md](docs/SUPABASE.md).

Nenhum dos caminhos insere dados de demonstração.

## 4. Execução

Desenvolvimento:

```bash
python manage.py runserver
```

Produção (exemplo):

```bash
python manage.py collectstatic --noinput
gunicorn config.wsgi --bind 0.0.0.0:8000 --workers 3
```

Com `DJANGO_DEBUG=false`, os estáticos são servidos pelo WhiteNoise. Verifique a
configuração com `python manage.py check --deploy`.

## 5. Primeira empresa e primeiro gerente

1. Acesse `/empresa/cadastro/` (link “Cadastre sua empresa” na tela de login).
2. Preencha os dados da empresa (CNPJ válido, endereço, quantidade de mesas) e
   do **gerente responsável** (nome, e-mail, senha). Tudo é criado numa única
   transação e você entra automaticamente como gerente.
3. Sugestão de ordem para preparar a operação:
   1. **Categorias** (Cozinha → Categorias);
   2. **Alimentos**: ingredientes (base, com “controla estoque”), preparações
      (intermediário) e produtos vendidos (final, com preço);
   3. **Receitas** dos intermediários e finais;
   4. **Estoque** → Registrar entrada para os ingredientes e produtos prontos;
   5. **Usuários**: atendentes, cozinheiros e auxiliares.
4. O atendente entra, abre a comanda em **Mesas e comandas**, faz o pedido; a
   cozinha acompanha em **Fila de pedidos**; o atendente entrega e fecha a mesa.

Conta técnica opcional (apenas para o Django Admin em `/admin/`, sem empresa e
sem acesso às telas de gestão): `python manage.py createsuperuser`.

## 6. Testes

Os testes usam um **banco PostgreSQL de testes isolado** criado pelo Django
(`test_<nome>`) e o executor recusa rodar contra hosts do Supabase. Use um
PostgreSQL local com permissão de criar bancos:

```bash
DATABASE_URL=postgresql://usuario:senha@localhost:5432/sabortech DB_SSLMODE=disable DJANGO_DEBUG=true python manage.py test
```

Cobertura (94 testes): login e redirecionamento por perfil; bloqueio de usuário
e empresa inativos (inclusive sessão aberta); acesso exclusivo do gerente;
isolamento entre empresas (URLs diretas, POST com ids alheios, serviços);
relacionamentos entre empresas; custos de receita com rendimento e conversões;
ciclos diretos e indiretos; baixa de estoque via sub-receita; estoque
insuficiente sem pedido parcial; estorno único; estorno com consumo original
após mudança de receita; preços históricos; transições e perfis; persistência
do prazo do cronômetro; fechamento, pagamento e duplicidade; faturamento e
ticket médio; limites de data no fuso de São Paulo; CSV com proteção contra
fórmulas; **concorrência real no PostgreSQL** (última unidade, idempotência
paralela, fechamento paralelo, abertura paralela de comanda, cancelamento
paralelo).

Verificação do SQL do Supabase contra as migrations:

```bash
SCRATCH_ADMIN_URL=postgresql://usuario:senha@localhost:5432/postgres scripts/verify_supabase_sql.sh
```

## 7. Situação da entrega

### Implementado

- Todos os módulos do escopo: cadastro atômico empresa+gerente, login por
  e-mail, logout (POST), troca de senha, perfis e menus por perfil, usuários,
  configurações e mesas, categorias, alimentos, receitas com custo e ciclos,
  estoque com histórico, cardápio, mesas/comandas, pedidos com idempotência,
  Kanban com cronômetro persistente e polling, cancelamentos com estorno,
  fechamento com pagamento, Home e quatro relatórios com filtros, paginação e CSV.
- **Interface adaptada das telas do projeto Sabor_Tech** (identidade visual: sidebar
  verde-petróleo, DM Sans/Space Grotesk, login dividido, PDV com cards e painel da mesa,
  cardápio em cards, receitas em painéis numerados, cartões de perfil de acesso).
- **Novos módulos**: Clientes (cadastro, vínculo à comanda, histórico e preferências),
  Desempenho da cozinha (pedidos medidos + preparos internos, ranking por pessoa),
  Painel de relatórios (receita × custo × lucro, perdas, insumos por categoria,
  horários de pico, análises automáticas, exportação CSV e impressão/PDF) e
  Lucratividade por pedido (custo registrado na venda).
- SQL do Supabase gerado e verificado; RLS e revogação para `anon`/`authenticated`.
- Interface responsiva em português, paleta como tokens CSS, CSP restritiva.

### Validado neste ambiente (PostgreSQL 16 local, Python 3.13)

- `python manage.py test`: **105 testes OK**, incluindo concorrência com threads.
  Também conferido que o teste da última unidade **falha** se os bloqueios forem
  removidos.
- `scripts/verify_supabase_sql.sh`: schema dos arquivos SQL **idêntico** ao das
  migrations; `migrate --check` e `makemigrations --check` sem pendências.
- Arquivo de segurança testado com papéis `anon`/`authenticated` simulados:
  acesso negado e RLS ativo.
- Fluxo completo no navegador (Playwright/Chromium): cadastro → categorias →
  alimentos → receitas → entradas de estoque → funcionários → comanda → pedido
  (celular) → Kanban (tablet) com recarga sem reiniciar o prazo → atualização
  automática na tela do garçom → fechamento com Pix → Home com R$ 98,80 e
  estoque baixado corretamente. Sem erros de console/CSP.
- Sem rolagem horizontal em 11 telas nas larguras 375, 768 e 1366 px; sidebar
  fixa no desktop; menu mobile com `Esc` e foco.
- `check --deploy` (apenas o aviso opcional de HSTS preload) e execução com
  gunicorn + WhiteNoise e `DEBUG=false`.

### Não validado / pendente

- **Conexão real com o Supabase não foi testada** (sem credenciais neste
  ambiente). A configuração (SSL, pooler) e os arquivos SQL foram validados
  apenas em PostgreSQL 16 local. Execute os passos de `docs/SUPABASE.md` e
  `python manage.py migrate --check` no projeto real.
- Não há limitação de tentativas de login (rate limiting); recomenda-se
  configurá-la no proxy/hospedagem em produção.
- Fora do escopo por definição: fluxo de delivery, pagamento parcial/divisão,
  taxa de serviço, descontos, reabertura/estorno financeiro, XLSX nativo (o painel exporta CSV e PDF pela impressão do navegador),
  produção em lotes.

## 8. Capturas de tela

Geradas com dados de demonstração digitados no ambiente de validação (não incluídos na instalação):

| Login | Home do gerente | Atendimento |
|---|---|---|
| ![Login](docs/capturas/login_desktop.png) | ![Home](docs/capturas/home_desktop.png) | ![Atendimento](docs/capturas/atendimento_desktop.png) |

| Relatórios | Fila da cozinha (tablet) | Novo pedido (celular) |
|---|---|---|
| ![Relatórios](docs/capturas/relatorios_desktop.png) | ![Kanban](docs/capturas/kanban_tablet.png) | ![Pedido](docs/capturas/pedido_celular.png) |

Outras: [cardápio](docs/capturas/cardapio_desktop.png), [desempenho da cozinha](docs/capturas/desempenho_desktop.png), [clientes](docs/capturas/clientes_desktop.png).
