# 👥 Human Resources Management (RH Management)

![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![Chart.js](https://img.shields.io/badge/Chart.js-FF6384?style=for-the-badge&logo=chartdotjs&logoColor=white)

Sistema web Full Stack de gestão de Recursos Humanos que cobre o ciclo completo de pessoas em uma ou mais empresas: **planejamento do quadro → abertura de vagas → recrutamento → contratação → benefícios → controle de ponto → desligamento**, com dashboard de indicadores e trilha de auditoria de todas as alterações.

Projeto desenvolvido como trabalho de conclusão (TCC) do curso de Aprendizagem Industrial em Assistente de Programação Web — **SENAI**.

---

## 📌 Visão geral

O sistema atende a um RH que administra **várias empresas** ao mesmo tempo. Em vez de planilhas separadas, tudo fica em um painel único, com dois perfis de acesso e um portal separado para o colaborador bater o ponto.

| Perfil | Como entra | O que acessa |
|--------|-----------|--------------|
| **Administrador** (nível 1) | Tela de login → `mainAdm.php` | Todos os módulos, incluindo **Empresas**, **Usuários** e **Histórico** |
| **Operador de RH** (nível 2) | Tela de login → `main.php` | Dashboard, Colaboradores, Vínculos, Contratos, Planejamento, Vagas, Ponto, Benefícios e Desligamentos |
| **Colaborador** | Portal `/public/ponto/` com CPF + PIN | Apenas o registro do próprio ponto |

---

## ⚙️ Módulos e funcionalidades

### 📊 Dashboard
Painel gerencial alimentado por uma API JSON (`dashboardApi.php`) e renderizado com **Chart.js**.
- Colaboradores ativos, empresas cadastradas e **custo mensal total** (salário + benefícios ativos).
- Resumo de recrutamento: vagas abertas, posições em aberto e candidatos em processo.
- **Déficit de pessoal**: diferença entre o quadro ideal planejado e o efetivo atual.
- **Alertas automáticos**: contratos que vencem em até 60 dias, vagas sem candidatos, déficit por empresa/cargo e cadastros pendentes (colaborador sem vínculo válido ou sem benefício ativo).

### 👤 Colaboradores
- Cadastro, edição e consulta com foto (upload de imagem).
- Cadastro **a partir de um candidato aprovado**: ao contratar, o sistema cria o vínculo trabalhista, ativa o colaborador, marca o candidato como *Contratado* e **encerra a vaga automaticamente** quando todas as posições são preenchidas.

### 📝 Vínculos trabalhistas
- Cargo, salário, tipo de vínculo (CLT, PJ, Estágio, Temporário, Autônomo), datas de início/término.
- **Jornada de trabalho** configurável: entrada, intervalo, saída, dias da semana e tolerância de atraso em minutos.
- O status do colaborador acompanha o status do vínculo.

### 📄 Contratos
- Listagem dos contratos com status, empresa, cargo e vigência.
- Página de **contrato individual** formatada (CPF/CNPJ, salário, benefícios ativos), pronta para impressão.

### 🗂️ Planejamento do quadro
- Define a quantidade **ideal** de pessoas por cargo em cada empresa e compara com o efetivo atual.
- Botão **"Solicitar contratação"**: gera uma vaga automaticamente com o número de posições que faltam.

### 💼 Vagas e recrutamento
- Cadastro de vagas (cargo, empresa, cidade, modalidade, salário, tipo de vínculo, descrição) com status *Aberta / Em análise / Encerrada*.
- Funil de candidatos por etapa: **Triagem → Entrevista → Proposta → Contratado / Reprovado**, com origem da candidatura e link do LinkedIn.

### 🎁 Benefícios
- Catálogo de benefícios por tipo, com valor e desconto, global ou específico de uma empresa.
- Vínculo de benefícios a colaboradores com **valor congelado no momento da concessão** (`valor_aplicado` / `desconto_aplicado`), de modo que reajustes futuros não alteram o histórico.

### 🕒 Controle de ponto
**Painel do RH** (`pages/ponto.php`): visão diária por empresa, com busca e filtro por data. Calcula a situação de cada colaborador com base na jornada cadastrada: *Presente, Atrasado, Folga, Fora da jornada, Sem registro* e pendências (*Intervalo / Retorno / Saída pendente*), além das horas trabalhadas.

**Portal do colaborador** (`public/ponto/`):
- Login por **CPF + PIN de 6 dígitos** (armazenado com `password_hash`).
- **Troca obrigatória do PIN** no primeiro acesso.
- Marcações sequenciais conforme a jornada: *Entrada → Início do intervalo → Retorno → Saída*.
- Proteção contra marcações repetidas (intervalo mínimo de 1 minuto), token **CSRF** e registro de IP e origem.

### 🚪 Desligamentos
- Registra motivo e data, inativa o colaborador, encerra o vínculo com a data de término e grava quem executou a ação.

### 🏢 Empresas *(somente administrador)*
- Cadastro, edição e exclusão com CNPJ, razão social, contato e status.

### 🔐 Usuários *(somente administrador)*
- Cadastro, edição e exclusão dos usuários do sistema, com definição do nível de acesso.

### 🧾 Histórico de alterações *(somente administrador)*
- **Trilha de auditoria** de todo o sistema: cada cadastro, edição, mudança de status ou exclusão grava a tabela, o campo, o valor anterior, o novo valor, a data e o usuário responsável.

### 🎨 Personalização
- Tema configurável (cores primária, secundária, menu, fundo e cartões) aplicado em todas as telas.
- Carrossel de fotos personalizável na tela de login.

---

## 🛠️ Tecnologias

| Camada | Tecnologias |
|--------|-------------|
| **Front-end** | HTML5, CSS3, JavaScript (Vanilla), Chart.js 4, Axios, ícones Lucide/Font Awesome, Google Fonts |
| **Back-end** | PHP (PDO com *prepared statements*, sessões, upload de arquivos) |
| **Banco de dados** | MySQL — 16 tabelas relacionais com chaves estrangeiras |
| **Comunicação** | API JSON para o dashboard e buscas assíncronas |
| **Ferramentas** | Git, GitHub, Laragon/XAMPP |

---

## 🏗️ Arquitetura

```mermaid
flowchart LR
    U[Administrador / Operador RH] --> P[Painel: main.php / mainAdm.php]
    P -->|iframe| M[pages/*.php<br/>módulos]
    M --> DB[(MySQL<br/>rhmanagement)]
    P --> API[src/APIs<br/>JSON]
    API --> DB
    C[Colaborador] --> PT[public/ponto<br/>CPF + PIN]
    PT --> DB
    M -. grava .-> H[historico_alteracoes]
```

O painel principal carrega cada módulo dentro de um `iframe`, e o menu lateral muda conforme o nível do usuário logado.

## 🗄️ Modelo de dados

```mermaid
erDiagram
    EMPRESAS ||--o{ VINCULO_TRABALISTA : possui
    EMPRESAS ||--o{ VAGAS : abre
    EMPRESAS ||--o{ PLANEJAMENTO : define
    CARGOS ||--o{ PLANEJAMENTO : "quadro ideal"
    CARGOS ||--o{ VAGAS : refere
    VAGAS ||--o{ CANDIDATOS : recebe
    VINCULO_TRABALISTA ||--o| COLABORADORES : "contrata"
    COLABORADORES ||--o{ COLABORADOR_BENEFICIO : recebe
    BENEFICIOS ||--o{ COLABORADOR_BENEFICIO : concedido
    COLABORADORES ||--o| COLABORADOR_ACESSOS : "PIN do ponto"
    COLABORADORES ||--o{ PONTO_MARCACOES : registra
    COLABORADORES ||--o{ DESLIGAMENTO : encerra
    ACESSOS ||--o{ HISTORICO_ALTERACOES : "autor"
```

Tabelas: `acessos`, `empresas`, `colaboradores`, `vinculo_trabalista`, `tipo_vinculo`, `statuss`, `beneficios`, `colaborador_beneficio`, `cargos`, `planejamento`, `vagas`, `candidatos`, `colaborador_acessos`, `ponto_marcacoes`, `desligamento` e `historico_alteracoes`.

## 📂 Estrutura do repositório

```text
Human-Resources-Management/
└── RH/
    ├── database/
    │   ├── BD.sql          # criação do banco e das tabelas
    │   ├── inserts.sql     # dados iniciais (status, vínculos, benefícios, usuário ADM)
    │   └── dados.sql       # dados de exemplo (opcional)
    ├── public/             # raiz web
    │   ├── index.php       # login
    │   ├── main.php        # painel do operador de RH
    │   ├── mainAdm.php     # painel do administrador
    │   ├── logout.php
    │   ├── pages/          # módulos (dashboard, colaboradores, vagas, ponto...)
    │   ├── ponto/          # portal de ponto do colaborador
    │   └── assets/         # css, js, imagens e uploads
    └── src/
        ├── config/         # conexão com o banco e gravação de histórico
        ├── APIs/           # endpoints JSON
        └── partials/       # componentes reutilizáveis
```

---

## 🚀 Como executar

**Pré-requisitos:** PHP 8+, MySQL/MariaDB e Apache (Laragon ou XAMPP).

```bash
git clone https://github.com/Davi-Profeta/Human-Resources-Management.git
```

1. **Servidor:** aponte o *document root* (ou copie a pasta) para `RH/public`.
2. **Banco de dados:** importe os scripts **nesta ordem**:
   1. `RH/database/BD.sql`
   2. `RH/database/inserts.sql`
   3. `RH/database/dados.sql` *(opcional — dados de exemplo para testes; use em banco novo)*
3. **Conexão:** confira usuário, senha e host em `RH/src/config/conexao.php` (padrão: `root` sem senha, banco `rhmanagement`).
4. **Acesse:** `http://localhost/` (ou o caminho configurado).

### Credenciais de teste

| Acesso | Usuário / CPF | Senha / PIN |
|--------|---------------|-------------|
| Administrador | `ADM` | `1234` |
| Portal de ponto *(com `dados.sql`)* | CPF de um colaborador ativo | PIN `123456` (troca obrigatória no 1º acesso) |

> ⚠️ Credenciais de demonstração. Altere-as antes de qualquer uso fora do ambiente local.

---

## 📈 Roadmap

- [x] Dashboard com indicadores e alertas
- [x] Planejamento de quadro e solicitação de contratação
- [x] Vagas e funil de candidatos
- [x] Benefícios com valor congelado por colaborador
- [x] Portal de ponto com PIN e painel de acompanhamento
- [x] Desligamentos e trilha de auditoria
- [ ] Integração do ponto com **ESP32 + RFID** (a tabela já possui o campo `origem` para identificar o dispositivo)
- [ ] Criptografia (`password_hash`) das senhas dos usuários administrativos
- [ ] Verificação de sessão em todas as páginas e endpoints da API
- [ ] Geração de PIN pela interface ao cadastrar um colaborador
- [ ] Gestão de documentos e atestados
- [ ] Testes automatizados
- [ ] Exportação de relatórios (PDF/Excel)

---

## 📚 Conhecimentos aplicados

Modelagem relacional e SQL (JOINs, subconsultas, agregações) · CRUD completo · autenticação, sessões e níveis de acesso · prepared statements (PDO) · proteção CSRF · hash de senhas (PIN) · upload de arquivos · APIs JSON · gráficos com Chart.js · regras de negócio de RH (jornada, tolerância, vínculos, quadro ideal) · auditoria de dados · versionamento com Git.

## 👨‍💻 Autoria

Desenvolvido em equipe por **Davi Henrique Profeta Gomes** e colegas de turma, como trabalho final do curso de Aprendizagem Industrial em Assistente de Programação Web — **SENAI Centro de Treinamento da Tecnologia da Informação (Belo Horizonte/MG)**.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/SEU-PERFIL)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Davi-Profeta)
