# Ability Health Control

Sistema corporativo de gestão de exames ocupacionais da Ability Tecnologia.

## Stack
React 19 + Vite + TypeScript + Tailwind CSS v4 + React Router DOM + React Hook Form + Zod + React Query + Firebase (Auth + Firestore) + Lucide React.

## Como rodar

```bash
npm install
cp .env.example .env.local   # preencha com as credenciais do seu projeto Firebase
npm run dev
```

## Configuração do Firebase

1. Crie um projeto em https://console.firebase.google.com
2. Ative **Authentication** (método E-mail/Senha) e **Firestore Database**
3. Em "Configurações do projeto" > "Seus apps", crie um app Web e copie as chaves para `.env.local`
4. Crie manualmente o primeiro usuário administrador:
   - Crie o usuário em Authentication > Users
   - Crie um documento na coleção `usuarios` com o **mesmo UID**, contendo:
     ```json
     {
       "uid": "<uid-do-usuario>",
       "nome": "Seu Nome",
       "email": "seu@email.com",
       "perfil": "administrador",
       "baseId": null,
       "status": "ativo",
       "criadoEm": "2026-07-15T00:00:00.000Z",
       "atualizadoEm": "2026-07-15T00:00:00.000Z"
     }
     ```

## Estrutura de pastas

```
src/
  components/
    ui/         -> primitivos de UI (Button, Input, Card, Badge...)
    layout/     -> Sidebar, Navbar, MainLayout
    shared/     -> componentes reutilizáveis entre módulos
  config/       -> firebase.ts, collections.ts, permissions.ts, menu.ts
  contexts/     -> AuthContext (login, logout, perfil)
  features/     -> um subdiretório por módulo de negócio (auth, dashboard, colaboradores...)
  routes/       -> ProtectedRoute
  pages/        -> páginas soltas (403, 404, Meu Perfil)
  types/        -> tipos globais (auth, permissions)
```

## Módulo Colaboradores

CRUD completo (`src/features/colaboradores`) com:
- Campos: Nome, CPF (validado e formatado), RE, Empresa, Base, Supervisor, Cargo, Telefone, E-mail, Data de Admissão, Status
- Pesquisa em tempo real (com debounce) por Nome, CPF, RE, Empresa ou Base
- Validação de CPF duplicado ao salvar
- Botões de criar/editar/excluir aparecem apenas conforme a permissão do perfil logado

Como os módulos **Empresas** e **Bases** ainda não têm CRUD próprio, o formulário
de Colaborador inclui um "cadastro rápido" (botão **+** ao lado do select) que
grava direto nas coleções `empresas`/`bases` do Firestore. Quando os módulos
completos forem construídos, vão gerenciar os **mesmos dados** — nada precisa
ser migrado.

## Controle de acesso por perfil

Toda a autorização (menu, rotas e botões) é derivada de uma única fonte:
`src/config/permissions.ts` (`PERMISSOES`). Não há páginas duplicadas para
Admin/Operador — o mesmo `MainLayout` e as mesmas rotas mudam de conteúdo
conforme o perfil resolvido no Firestore após o login.

## Status do desenvolvimento

- [x] Setup do projeto (Vite, Tailwind, estrutura de pastas)
- [x] Firebase (Auth + Firestore) configurado
- [x] Tema / Paleta Ability
- [x] Autenticação (login, identificação automática de perfil)
- [x] Layout principal (Sidebar + Navbar dinâmicos por perfil)
- [x] Rotas protegidas + página de Acesso Negado (403)
- [x] Dashboard (versão inicial, dados mockados)
- [x] Colaboradores (CRUD completo, com pesquisa e cadastro rápido de Empresa/Base)
- [ ] Exames (CRUD)
- [ ] Importação em massa
- [ ] Clínicas / Empresas / Bases (CRUD)
- [ ] Usuários (CRUD + Firebase Auth)
- [ ] Relatórios
- [ ] Configurações
- [ ] Firestore Security Rules
- [ ] Logs de auditoria
