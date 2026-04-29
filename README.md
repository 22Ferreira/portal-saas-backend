# Portal SaaS — Backend

Camada de dados e regras de negócio do portal. Responsável por garantir que cada usuário veja apenas o que tem permissão, registrar todas as ações do sistema e servir as informações que o frontend e as aplicações precisam.

---

## Visão Geral

O backend é o núcleo do portal. Ele não lida com interface — sua função é receber requisições, validar quem está fazendo o pedido, aplicar as regras de acesso e retornar os dados corretos.

```
Frontend → Backend → Banco de dados
              ↑
         Autenticação (valida identidade)
```

O backend confia na identidade fornecida pelo serviço de autenticação. Ele não gerencia senhas nem sessões — apenas garante que o usuário autenticado tem permissão para fazer o que está tentando fazer.

---

## Responsabilidades

- Validar a identidade do usuário em toda requisição
- Retornar apenas os dados que aquele usuário tem permissão de acessar
- Gerenciar empresas, usuários, aplicações e vínculos de acesso
- Registrar todas as ações relevantes para auditoria
- Servir a API que o frontend e as aplicações consomem

---

## Regras de Negócio

### Controle de acesso

Toda requisição chega acompanhada da identidade do usuário. O backend verifica:

1. Se o usuário existe e está ativo
2. Qual empresa ele pertence
3. Qual nível de permissão ele tem
4. Se aquela ação é permitida para esse nível

Nenhuma informação de outra empresa é retornada, mesmo que o usuário tente acessar diretamente.

### Hierarquia de permissões

**Administrador do portal** — acesso total. Pode criar empresas, vincular aplicações, gerenciar qualquer usuário e visualizar todos os logs.

**Administrador de empresa** — acesso restrito à sua empresa. Pode gerenciar os usuários da empresa e visualizar os acessos contratados.

**Usuário comum** — acesso de leitura. Pode consultar seu perfil e a lista de aplicações disponíveis para sua empresa.

### Isolamento entre empresas

Cada consulta é automaticamente filtrada pela empresa do usuário logado. Não existe forma de um usuário de uma empresa acessar dados de outra — isso é garantido pelo backend, não pelo frontend.

---

## Dados Gerenciados

O backend mantém dados complementares ao serviço de autenticação. Ele não duplica senhas ou sessões — apenas registra o que é necessário para as regras de negócio do portal.

**Usuários** — referência ao usuário autenticado, empresa à qual pertence e nível de acesso dentro do portal.

**Empresas** — cadastro de cada tenant do sistema, com suas configurações e status.

**Aplicações** — registro de cada aplicação disponível no ecossistema, com nome, endereço de acesso e status (ativa ou inativa).

**Acessos** — vínculo entre empresas e aplicações. Define quais aplicações cada empresa pode usar.

---

## Auditoria

O backend registra automaticamente toda ação relevante:

- Login e logout de usuários
- Acesso a cada aplicação
- Criação e edição de empresas
- Alterações de permissão
- Qualquer ação administrativa

Os registros são imutáveis — não podem ser editados ou apagados. Ficam disponíveis para consulta por administradores do portal.

---

## API

O backend expõe uma API consumida pelo frontend e, quando necessário, pelas próprias aplicações do ecossistema.

### Endpoints principais

**Usuário**
- Retorna os dados do usuário logado
- Retorna a lista de aplicações disponíveis para o usuário

**Administração de empresas**
- Lista, cria e edita empresas
- Vincula e desvincula aplicações de uma empresa

**Administração de usuários**
- Lista usuários de uma empresa
- Altera nível de acesso de um usuário

**Aplicações**
- Lista todas as aplicações cadastradas
- Cria e edita aplicações

**Auditoria**
- Retorna registros de acesso filtrados por empresa, usuário ou período

Todas as rotas exigem autenticação. Rotas administrativas exigem nível de permissão adequado.

---

## Segurança

- Nenhuma rota é acessível sem autenticação válida
- A identidade do usuário é verificada em cada requisição
- Dados de empresas diferentes nunca se misturam
- Logs de auditoria não podem ser alterados
- Variáveis sensíveis (credenciais, chaves) ficam fora do código

---

## Roadmap

### Fase 1 — Base
- [ ] Validação de identidade em todas as requisições
- [ ] Endpoint de aplicações disponíveis para o usuário
- [ ] Estrutura do banco de dados

### Fase 2 — Gestão
- [ ] Cadastro de empresas e usuários
- [ ] Vínculo de aplicações por empresa
- [ ] API completa de administração

### Fase 3 — Multi-tenant
- [ ] Isolamento garantido por empresa em todas as consultas
- [ ] Hierarquia de permissões completa
- [ ] Testes de isolamento entre tenants

### Fase 4 — Auditoria e integrações
- [ ] Registro automático de todas as ações
- [ ] API de consulta de logs
- [ ] Suporte a múltiplas aplicações integradas

---

## Padrões de Contribuição

- Commits semânticos: `feat:`, `fix:`, `chore:`, `docs:`
- Branches: `feature/nome`, `fix/nome`
- PRs passam por revisão antes do merge
- Variáveis de ambiente nunca vão no repositório

---

## Licença

A definir.
