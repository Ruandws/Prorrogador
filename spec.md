# SPEC.md — Automação de Atualização de Expiração

> **Versão:** 1.0 · **Status:** Em desenvolvimento · **Última revisão:** 2025-05

---

## Visão Geral

**O quê:** Automação de atualização em massa da data de expiração de usuários em um sistema web, operada via GUI por um operador humano.

**Por quê:** Reduzir retrabalho manual e erros humanos ao atualizar datas de expiração de múltiplos colaboradores, garantindo rastreabilidade e consistência.

**Quem usa:** Operadores internos que precisam atualizar lotes de usuários com frequência.

**Sucesso significa:**
- Operador autentica e processa um lote sem intervenção técnica
- Falhas individuais não interrompem o lote
- Todos os resultados ficam registrados com timestamp
- A interface informa progresso em tempo real

---

## Comandos

```bash
# Instalar dependências
pip install -r requirements.txt

# Executar aplicação
python main.py

# Lint e formatação
ruff check . && ruff format .
```

---

## Stack Técnica

- **Python 3.11+**
- **Playwright** — automação de browser
- **CustomTkinter ou Tkinter** — GUI
- **openpyxl / pandas** — leitura de planilhas `.xlsx`
- **csv (stdlib)** — leitura de `.csv`
- **logging (stdlib)** — sistema de logs
- **dataclasses** — modelos internos

---

## Estrutura do Projeto

```
project/
├── main.py          # GUI + entrada de dados + execução
├── automation.py    # Auth, busca, atualização, pipeline batch
├── sheet_loader.py  # Leitura de .xlsx e .csv
├── logs/            # Gerado em runtime
└── requirements.txt
```

---

## Estilo de Código

Seguir PEP 8. Preferir `dataclasses` a dicts soltos. Tratar exceções com contexto explícito.

```python
# ✅ Bom
@dataclass
class ResultadoExecucao:
    identificador: str
    status: str          # "sucesso" | "falha" | "nao_encontrado"
    mensagem: str
    timestamp: datetime

# ❌ Evitar
resultado = {"id": x, "ok": True}
```

---

## Git Workflow

- Branch padrão: `main`
- Feature branches: `feat/<descricao-curta>`
- Commits: `tipo: descrição` (ex: `fix: tratar encoding utf-8 em csv`)
- PRs exigem testes passando antes do merge

---

## Boundaries (Fronteiras de Atuação)

| Tier | Regra |
|------|-------|
| ✅ **Always** | Fechar browser no bloco `finally` |
| ✅ **Always** | Registrar timestamp em todo evento de log |
| ✅ **Always** | Continuar o lote após falha individual |
| ⚠️ **Ask first** | Alterar estrutura dos modelos de dados |
| ⚠️ **Ask first** | Adicionar nova dependência ao projeto |
| ⚠️ **Ask first** | Mudar comportamento do datepicker |
| 🚫 **Never** | Commitar credenciais ou senhas |
| 🚫 **Never** | Interromper o pipeline batch por erro unitário |
| 🚫 **Never** | Assumir encoding UTF-8 sem fallback em CSVs |

---

## Módulos

### 1. `main.py` — GUI + Entrada de Dados

**Objetivo:** Centralizar tudo que o operador vê e interagi, validar entradas e disparar a execução.

**Responsabilidades:**
- Campos: operador, senha, CPF ou arquivo, nova data
- Botão de execução
- Área de log em tempo real
- Validação de data (inválida ou passada é rejeitada antes de abrir o browser)
- Validação de existência do arquivo de planilha
- Placeholder de UI não interfere na validação

**Regras de entrada:**
- CPF tem prioridade sobre Login quando ambos existem
- Data inválida ou passada é rejeitada antes de qualquer acesso ao browser

**Roadmap (não implementar agora):**
- Barra de progresso visual
- Histórico de execuções anteriores
- Drag-and-drop de planilha
- Preview dos registros antes de executar

---

### 2. `automation.py` — Auth, Busca, Atualização e Pipeline

**Objetivo:** Tudo que o Playwright executa — do login ao resumo final.

**Autenticação:**
- Abrir browser, preencher credenciais, detectar erro de login
- Retornar sessão válida ou lançar exceção amigável
- Browser sempre fechado no `finally`

**Pesquisa de usuário:**
- Se `cpf` disponível → buscar por CPF; senão → buscar por Login
- Usuário não encontrado → log + continuar lote
- Resultado duplicado → log de ambiguidade + pular registro
- Timeout → retry configurável

**Atualização de expiração:**
- Receber data já validada pelo `main.py`
- Tratar comportamento instável do datepicker (Escape se necessário)
- Confirmar que a data persiste após salvar

**Pipeline batch:**
```
Ler planilha → Validar registros → Login único → Loop de usuários → Salvar resultados
```
- Erro individual: logar, marcar como `"falha"`, avançar para o próximo
- Exibir progresso: `Processando 3/47 — joao.silva`
- Ao final: resumo (sucessos / falhas / não encontrados)

**Logs (embutidos neste módulo):**

| Evento | Nível |
|--------|-------|
| Login realizado | INFO |
| Usuário encontrado | INFO |
| Usuário não encontrado | WARNING |
| Atualização realizada | INFO |
| Erro inesperado | ERROR |

Saídas: console + arquivo `.log` em `logs/`

---

### 3. `sheet_loader.py` — Leitura de Planilhas

**Objetivo:** Ler `.xlsx` e `.csv` de forma resiliente, normalizando colunas.

**Colunas aceitas → mapeamento interno:**

| Coluna na planilha | Campo interno |
|--------------------|---------------|
| `CPF`, `cpf` | `cpf` |
| `Login`, `login`, `Usuário`, `usuario` | `login` |

**Saída esperada:**
```python
[
    {"cpf": "12345678900", "login": None},
    {"cpf": None,          "login": "joao.silva"},
    {"cpf": "98765432100", "login": "maria.santos"},  # CPF tem prioridade
]
```

**Regras:**
- Ignorar linhas completamente vazias
- Strip em todos os campos
- CSV: tentar `utf-8`, fallback para `latin-1`
- Arquivo inválido ou coluna obrigatória ausente → erro amigável, sem traceback raw

---

## Modelos de Dados

```python
@dataclass
class RegistroPlanilha:
    cpf: str | None
    login: str | None

@dataclass
class ResultadoExecucao:
    identificador: str
    status: str              # "sucesso" | "falha" | "nao_encontrado"
    mensagem: str
    timestamp: datetime
```

---

## Estrutura Esperada da Planilha

| CPF | Login |
|-----|-------|
| 12345678900 | |
| | joao.silva |
| 98765432100 | maria.santos |

**Regras:** pelo menos um identificador por linha; CPF tem prioridade operacional quando ambos presentes.

---

## Self-Check (Conformance)

### Entrada de Dados (`main.py`)
- [ ] Todos os campos obrigatórios têm validação antes de abrir o browser
- [ ] Data inválida é bloqueada com mensagem clara
- [ ] Data passada é rejeitada
- [ ] Placeholder de UI não passa na validação

### Planilhas (`sheet_loader.py`)
- [ ] `.xlsx` funciona
- [ ] `.csv` funciona (UTF-8 e latin-1)
- [ ] Colunas variantes são normalizadas corretamente
- [ ] Linhas vazias são ignoradas sem erro
- [ ] Arquivo inválido gera mensagem amigável, não traceback

### Autenticação (`automation.py`)
- [ ] Credenciais inválidas são detectadas e reportadas
- [ ] Timeout de login é tratado
- [ ] Browser sempre fechado no `finally`

### Pesquisa de Usuário (`automation.py`)
- [ ] Busca por CPF funciona
- [ ] Busca por Login funciona quando CPF ausente
- [ ] Usuário inexistente não interrompe o lote
- [ ] Timeout de busca é tratado com retry

### Atualização de Expiração (`automation.py`)
- [ ] Campo de data aceita preenchimento automático
- [ ] Escape do datepicker tratado quando necessário
- [ ] Persistência da alteração é confirmada antes de avançar

### Pipeline Batch (`automation.py`)
- [ ] Erro individual não encerra o lote
- [ ] Progresso é exibido durante execução
- [ ] Resultados (sucesso/falha/não encontrado) são armazenados
- [ ] Resumo final é exibido ao operador

### Logs (`automation.py`)
- [ ] Todo evento tem timestamp
- [ ] Erros têm contexto (qual usuário, qual etapa)
- [ ] Arquivo `.log` é gerado a cada execução