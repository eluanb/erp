# Definição Arquitetural Inicial — ERP SaaS

## 1. Objetivo

Construir um ERP SaaS multi-tenant utilizando Laravel, Filament e PostgreSQL, seguindo uma arquitetura em camadas, com separação clara entre domínio, aplicação, infraestrutura e apresentação.

O sistema deverá ser projetado para crescer de forma organizada, evitando acoplamento direto do domínio com Laravel, Eloquent, Filament ou qualquer outro detalhe técnico da infraestrutura.

---

## 2. Stack Base

A stack principal do projeto será:

* Laravel
* Laravel Octane
* Filament v5
* PostgreSQL
* Redis
* Laravel Queue
* Laravel Horizon
* Laravel Pulse
* Laravel Telescope apenas para desenvolvimento/homologação

O storage será local na fase inicial.

Storage remoto, como S3, MinIO, Cloudflare R2 ou equivalente, ficará previsto apenas como evolução futura.

Mesmo usando storage local, o projeto deverá utilizar uma abstração própria para manipulação de arquivos, evitando acoplamento direto do domínio, aplicação ou apresentação ao filesystem do Laravel.

---

## 3. Diretriz Arquitetural Principal

O domínio do ERP não deve depender diretamente do Laravel.

A regra principal é:

> O domínio representa o negócio. Laravel, Filament, Eloquent, PostgreSQL, Redis, filas, cache, storage e integrações externas são detalhes de infraestrutura ou apresentação.

O domínio não deve utilizar diretamente:

* Models Eloquent
* Requests do Laravel
* FormRequests
* Facades
* Auth::user()
* DB::transaction()
* Storage::disk()
* Jobs do Laravel
* Notifications do Laravel
* Resources do Filament
* Pages do Filament
* Widgets do Filament

A camada de aplicação será responsável por orquestrar os casos de uso.

A infraestrutura será responsável por implementar persistência, filas, cache, storage, autenticação, integrações e detalhes técnicos.

A apresentação será responsável por expor as funcionalidades via Filament, API ou outros canais futuros.

---

## 4. Estilo Arquitetural

O ERP será desenvolvido como um Monólito Modular em Camadas, organizado por contextos e sub-contextos de negócio.

Não será iniciado como microserviços.

A organização principal será:

* Contexto: grande área de negócio
* Sub-contexto: recorte menor dentro de um contexto
* Camada: separação técnica de responsabilidade
* Módulo: implementação técnica, visual ou operacional derivada de um contexto

Exemplo:

* Contexto: ERP
* Sub-contexto: Comercial / Pedidos
* Camadas:

  * Domain/ERP/Comercial/Pedidos
  * Application/ERP/Comercial/Pedidos
  * Infrastructure/ERP/Comercial/Pedidos/Persistence
  * Presentation/ERP/Comercial/Pedidos/Filament

---

## 5. Organização de Pastas

A estrutura deverá ser orientada primeiro por contexto e sub-contexto, depois pelo detalhe técnico.

Modelo base:

```
app/
├── Domain/
│   ├── Plataforma/
│   │   ├── Tenants/
│   │   ├── Planos/
│   │   ├── Assinaturas/
│   │   ├── Modulos/
│   │   └── Auditoria/
│   │
│   ├── Tenant/
│   │   ├── Usuarios/
│   │   ├── Perfis/
│   │   ├── Permissoes/
│   │   ├── Empresas/
│   │   └── Filiais/
│   │
│   └── ERP/
│       ├── Comercial/
│       ├── Estoque/
│       ├── Financeiro/
│       ├── Fiscal/
│       └── Compras/
│
├── Application/
│   ├── Plataforma/
│   ├── Tenant/
│   └── ERP/
│
├── Infrastructure/
│   ├── Plataforma/
│   ├── Tenant/
│   ├── Tenancy/
│   └── ERP/
│
└── Presentation/
    ├── Plataforma/
    │   └── Admin/
    │       └── Filament/
    │
    └── ERP/
        └── App/
            └── Filament/
```

Exemplo detalhado para um sub-contexto:

```
app/
├── Domain/
│   └── ERP/
│       └── Comercial/
│           └── Pedidos/
│               ├── Entities/
│               ├── ValueObjects/
│               ├── Events/
│               ├── Exceptions/
│               └── Contracts/
│
├── Application/
│   └── ERP/
│       └── Comercial/
│           └── Pedidos/
│               ├── UseCases/
│               ├── DTOs/
│               ├── Commands/
│               └── Services/
│
├── Infrastructure/
│   └── ERP/
│       └── Comercial/
│           └── Pedidos/
│               ├── Persistence/
│               │   ├── Eloquent/
│               │   ├── Repositories/
│               │   └── Mappers/
│               ├── Queue/
│               ├── Events/
│               └── Integrations/
│
└── Presentation/
    └── ERP/
        └── Comercial/
            └── Pedidos/
                └── Filament/
                    ├── Resources/
                    ├── Pages/
                    ├── Widgets/
                    └── Actions/
```

Preferir:

* Infrastructure/ERP/Comercial/Pedidos/Persistence
* Presentation/ERP/Comercial/Pedidos/Filament

Evitar:

* Infrastructure/Persistence/ERP/Comercial/Pedidos
* Presentation/Filament/ERP/Comercial/Pedidos

Motivo: o negócio deve conduzir a arquitetura, não o framework.

---

## 6. Painéis do Filament

O sistema terá dois painéis principais no Filament:

1. Painel Administrativo da Plataforma
2. Painel Cliente / ERP

Estrutura conceitual:

```
Filament
├── AdminPanelProvider
│   └── Painel Administrativo da Plataforma
│
└── AppPanelProvider
    └── Painel Cliente / ERP
```

---

## 7. Painel Administrativo da Plataforma

O Painel Administrativo será usado pela equipe interna da plataforma.

Path sugerido:

```
/admin
```

Este painel não será tenant-aware.

Responsabilidades:

* Gerenciar tenants
* Gerenciar planos
* Gerenciar assinaturas
* Gerenciar módulos disponíveis
* Habilitar ou bloquear tenants
* Gerenciar usuários internos da plataforma
* Gerenciar perfis internos da plataforma
* Acompanhar logs globais
* Acompanhar métricas da plataforma
* Executar rotinas de suporte
* Gerenciar rotinas administrativas do SaaS

Perfis internos da plataforma:

* Super Admin
* Suporte
* Financeiro
* Comercial
* Implantação
* Auditoria

Esses perfis pertencem à plataforma, não ao cliente do ERP.

Usuários internos da plataforma não devem utilizar perfis criados dentro de tenants.

---

## 8. Painel Cliente / ERP

O Painel Cliente será usado pelos usuários de cada tenant.

Path sugerido:

```
/app/{tenant:slug}
```

Este painel será tenant-aware usando o recurso de Tenancy do Filament.

Responsabilidades:

* Operação do ERP
* Comercial
* Estoque
* Financeiro
* Fiscal
* Compras
* Cadastros
* Relatórios
* Configurações do tenant
* Empresas
* Matriz e filiais
* Usuários do tenant
* Perfis de acesso do tenant

Configuração conceitual do painel:

```
use App\Infrastructure\Tenancy\Persistence\Eloquent\Models\TenantModel;
use Filament\Panel;
use Filament\PanelProvider;

class AppPanelProvider extends PanelProvider
{
    public function panel(Panel $panel): Panel
    {
        return $panel
            ->id('app')
            ->path('app')
            ->login()
            ->tenant(
                TenantModel::class,
                slugAttribute: 'slug',
            );
    }
}
```

---

## 9. Tenant

O nome interno da entidade principal será:

```
Tenant
```

Não utilizar o nome interno Contratante.

O Tenant representa a conta principal dentro da aplicação SaaS.

Um Tenant poderá possuir:

* Várias empresas
* Usuários
* Perfis de acesso
* Configurações
* Módulos habilitados
* Dados operacionais do ERP

Estrutura conceitual:

```
Tenant
├── Empresas
│   ├── Matriz
│   └── Filiais
├── Usuários
├── Perfis de acesso
├── Configurações
└── Módulos habilitados
```

Entidade conceitual:

```
tenants
├── id
├── nome
├── slug
├── documento
├── status
├── plano_id
├── created_at
└── updated_at
```

O Tenant é o limite principal de isolamento do SaaS.

Todo dado operacional sensível do ERP deverá estar vinculado a um tenant.

---

## 10. Empresas e Filiais

Um Tenant poderá possuir várias Empresas.

Uma Empresa poderá possuir uma Matriz e várias Filiais.

Estrutura conceitual:

```
Tenant
├── Empresa A
│   ├── Matriz
│   ├── Filial 01
│   └── Filial 02
│
└── Empresa B
    ├── Matriz
    └── Filial 01
```

Tabela conceitual de empresas:

```
empresas
├── id
├── tenant_id
├── razao_social
├── nome_fantasia
├── cnpj
├── inscricao_estadual
├── status
└── created_at
```

Tabela conceitual de filiais:

```
filiais
├── id
├── tenant_id
├── empresa_id
├── tipo
├── nome
├── cnpj
├── inscricao_estadual
├── endereco
├── status
└── created_at
```

O campo tipo poderá indicar:

* matriz
* filial

Regras:

* Uma empresa deve possuir apenas uma matriz ativa.
* Uma empresa pode possuir várias filiais.
* Toda filial pertence a uma empresa.
* Toda empresa pertence a um tenant.
* A matriz também deve ser tratada como uma unidade operacional da empresa.

---

## 11. Usuários do Tenant

Um usuário poderá participar de um ou mais tenants.

Tabela conceitual de usuários:

```
users
├── id
├── name
├── email
├── password
└── status
```

Relacionamento entre usuário e tenant:

```
tenant_user
├── id
├── tenant_id
├── user_id
├── perfil_id
├── is_master
├── status
├── created_at
└── updated_at
```

Regras:

* Um tenant possui vários usuários.
* Um usuário pode acessar vários tenants.
* Um usuário pode ter perfil diferente em cada tenant.
* Usuários do tenant não possuem permissões administrativas da plataforma.
* O vínculo do usuário com o tenant deve ser auditável.

---

## 12. Master do Tenant

Cada tenant deverá possuir exatamente um usuário master ativo.

O master é o usuário principal da conta SaaS.

Responsabilidades do master:

* Gerenciar usuários do tenant
* Criar perfis de acesso
* Editar perfis de acesso
* Definir permissões dos perfis
* Definir acesso por empresa e filial
* Gerenciar configurações administrativas do tenant
* Transferir o papel de master para outro usuário

Regras:

* Deve existir apenas um master ativo por tenant.
* O master pode ser transferido para outro usuário do mesmo tenant.
* A transferência deve gerar auditoria.
* O master antigo deixa de ser master.
* O master antigo pode continuar com outro perfil.
* Não será permitido remover, bloquear ou inativar o único master sem transferência prévia.
* A regra de master único deve existir na aplicação e no banco de dados.

Constraint recomendada no PostgreSQL:

```
CREATE UNIQUE INDEX unique_master_por_tenant
ON tenant_user (tenant_id)
WHERE is_master = true;
```

---

## 13. Perfis do Tenant

O próprio cliente poderá criar seus perfis dentro do Painel Cliente.

Esses perfis pertencem ao tenant e não são compartilhados com outros tenants.

Tabela conceitual de perfis:

```
perfis
├── id
├── tenant_id
├── nome
├── descricao
├── status
├── created_at
└── updated_at
```

Exemplos de perfis:

* Administrador
* Vendedor
* Estoquista
* Financeiro
* Fiscal
* Comprador
* Operador de Caixa
* Gerente

Tabela conceitual de permissões:

```
perfil_permissoes
├── id
├── perfil_id
├── permissao
├── permitido
└── created_at
```

Exemplos de permissões internas:

```
comercial.pedidos.visualizar
comercial.pedidos.criar
comercial.pedidos.editar
comercial.pedidos.cancelar

estoque.produtos.visualizar
estoque.produtos.criar
estoque.produtos.editar
estoque.movimentacoes.criar

financeiro.contas_receber.visualizar
financeiro.contas_receber.baixar
financeiro.contas_pagar.visualizar
financeiro.contas_pagar.baixar

fiscal.nfce.emitir
fiscal.nfe.emitir
fiscal.documentos.cancelar

admin.usuarios.visualizar
admin.usuarios.criar
admin.usuarios.editar
admin.perfis.editar
```

Na interface, as permissões devem ser apresentadas de forma amigável.

Exemplo:

```
Pedidos de venda
[ ] Visualizar
[ ] Criar
[ ] Editar
[ ] Cancelar
```

---

## 14. Acesso por Empresa e Filial

Como um tenant pode ter várias empresas e filiais, um usuário pode ter acesso total ou parcial.

Modelo sugerido:

```
usuario_acessos_operacionais
├── id
├── tenant_id
├── user_id
├── empresa_id
├── filial_id nullable
├── perfil_id
├── status
└── created_at
```

Regras:

* Um usuário pode acessar todas as empresas do tenant.
* Um usuário pode acessar apenas empresas específicas.
* Um usuário pode acessar apenas filiais específicas.
* Um usuário pode ter perfis diferentes por empresa ou filial.
* Toda consulta operacional deve respeitar tenant_id.
* Quando aplicável, deve respeitar também empresa_id e filial_id.

Exemplo:

```
Usuário: João

Tenant: Loja Exemplo
├── Empresa A / Matriz → Perfil Financeiro
├── Empresa A / Filial 01 → Perfil Financeiro
└── Empresa B → Sem acesso
```

---

## 15. Perfis da Plataforma

O Painel Administrativo terá perfis próprios, separados dos perfis do tenant.

Tabela conceitual de usuários internos:

```
platform_users
├── id
├── user_id
├── status
└── created_at
```

Tabela conceitual de perfis internos:

```
platform_profiles
├── id
├── nome
├── descricao
├── status
└── created_at
```

Tabela conceitual de permissões internas:

```
platform_profile_permissions
├── id
├── platform_profile_id
├── permissao
├── permitido
└── created_at
```

Exemplos de perfis da plataforma:

Super Admin:

* Acesso total à plataforma
* Uso restrito e auditado

Suporte:

* Visualiza tenants
* Visualiza logs técnicos
* Pode apoiar implantação
* Não altera plano ou cobrança

Financeiro:

* Visualiza planos
* Visualiza assinaturas
* Gerencia cobrança
* Não acessa operação interna dos tenants

Comercial:

* Visualiza leads/clientes
* Visualiza planos
* Não acessa dados operacionais

Auditoria:

* Visualiza logs
* Visualiza ações críticas
* Não altera dados

---

## 16. Separação Obrigatória entre Plataforma e Tenant

A separação entre plataforma e tenant é obrigatória.

Painel Admin:

* Perfis da plataforma
* Usuários internos
* Gestão de tenants
* Planos
* Assinaturas
* Logs globais
* Métricas globais
* Sem operação direta do ERP

Painel Cliente:

* Usuários do tenant
* Perfis do tenant
* Empresas
* Filiais
* Operação do ERP
* Configurações do tenant

Regras:

* Usuários do tenant não possuem permissões da plataforma.
* Usuários da plataforma não usam perfis criados dentro do tenant.
* Perfis do tenant não são compartilhados entre tenants.
* Perfis da plataforma não são usados dentro da operação do ERP.
* Acesso de suporte ao ambiente de um tenant deve ser tratado como recurso especial.

Caso exista acesso de suporte ao ambiente do tenant, ele deverá possuir:

* Autorização
* Expiração
* Motivo
* Auditoria
* Rastreabilidade

---

## 17. Isolamento dos Dados

A fase inicial utilizará:

* Um único banco PostgreSQL
* Um único schema
* Isolamento por tenant_id

Exemplo de tabelas operacionais:

```
pedidos
├── id
├── tenant_id
├── empresa_id
├── filial_id
├── cliente_id
└── valor_total

produtos
├── id
├── tenant_id
├── empresa_id
├── codigo
├── descricao
└── status

contas_receber
├── id
├── tenant_id
├── empresa_id
├── filial_id
├── cliente_id
├── vencimento
└── valor
```

O isolamento deve ser aplicado em múltiplas camadas:

* Tenancy do Filament
* Middleware tenant-aware
* Policies
* Repositories tenant-aware
* Constraints no banco
* Auditoria
* Testes automatizados

A aplicação não deve depender exclusivamente do Filament para garantir isolamento de dados.

---

## 18. Contextos Principais

A divisão inicial dos contextos será:

```
Contexto Plataforma
├── Tenants
├── Planos
├── Assinaturas
├── Módulos
├── Usuários da Plataforma
├── Perfis da Plataforma
└── Auditoria

Contexto Tenant
├── Usuários do Tenant
├── Perfis do Tenant
├── Permissões
├── Empresas
├── Filiais
└── Configurações

Contexto ERP
├── Comercial
├── Estoque
├── Financeiro
├── Fiscal
├── Compras
├── Cadastros
└── Relatórios
```

---

## 19. Regras para Laravel Octane

Como o projeto utilizará Laravel Octane, o código deve evitar estado compartilhado indevido entre requisições.

Regras:

* Não armazenar dados de usuário atual em propriedades estáticas.
* Não manter Tenant atual em singleton mutável sem limpeza por request.
* Não guardar estado de request em services compartilhados.
* Usar middleware para resolver o contexto do tenant por request.
* Garantir que serviços sensíveis ao request sejam reconstruídos ou recebam contexto explicitamente.
* Evitar cache local em memória para dados de usuário, tenant ou permissão sem estratégia clara de invalidação.

---

## 20. Regras para Filament

Filament será usado como camada de apresentação.

Resources, Pages, Widgets e Actions do Filament não devem conter regra de negócio complexa.

O Filament deve chamar casos de uso da camada Application.

Exemplo correto:

```
Filament Action
    chama
Application UseCase
    usa
Domain
    persiste através de
Repository Contract
    implementado em
Infrastructure
```

Exemplo incorreto:

```
Filament Resource
    contém regra fiscal
    manipula Eloquent diretamente
    grava múltiplas tabelas
    executa regra de domínio
    dispara efeitos colaterais sem caso de uso
```

---

## 21. Regras para Persistência

A persistência será detalhe de infraestrutura.

O domínio define contratos.

A infraestrutura implementa os contratos usando Eloquent/PostgreSQL.

Exemplo conceitual:

```
Domain/ERP/Comercial/Pedidos/Contracts/PedidoRepository.php

Infrastructure/ERP/Comercial/Pedidos/Persistence/Repositories/EloquentPedidoRepository.php
```

Models Eloquent devem ficar na camada Infrastructure.

Repositories devem respeitar tenant_id.

Mappers devem converter entre Models Eloquent e entidades/objetos do domínio quando necessário.

---

## 22. Regras para Storage

O storage será local na fase inicial.

Mesmo assim, não usar diretamente Storage::disk() em domínio, aplicação ou apresentação.

Criar uma abstração própria.

Exemplo:

```
interface FileStorageContract
{
    public function save(string $path, string $content): string;

    public function get(string $path): string;

    public function delete(string $path): void;

    public function exists(string $path): bool;
}
```

Implementação inicial:

```
Infrastructure/Shared/Storage/LocalFileStorage
```

Storage remoto fica previsto como evolução futura, sem alterar o domínio.

---

## 23. Regras para Filas

Processos demorados ou externos devem ser enviados para filas.

Exemplos:

* Emissão de NF-e
* Emissão de NFC-e
* Envio de e-mail
* Geração de relatórios pesados
* Importação de produtos
* Integrações externas
* Sincronizações
* Processamento de rotinas financeiras
* Processamento de rotinas fiscais

Laravel Queue e Horizon serão usados como infraestrutura.

O domínio não deve depender diretamente de Jobs do Laravel.

---

## 24. Regras para Auditoria

Ações sensíveis devem gerar auditoria.

Exemplos de ações auditáveis:

* Transferência de master
* Criação de usuário
* Alteração de perfil
* Alteração de permissões
* Acesso de suporte ao tenant
* Alteração de plano
* Bloqueio ou desbloqueio de tenant
* Emissão ou cancelamento fiscal
* Baixa financeira
* Exclusões lógicas
* Alterações críticas de configuração

A auditoria deve registrar, quando possível:

* tenant_id
* user_id
* empresa_id
* filial_id
* ação executada
* entidade afetada
* dados anteriores
* dados novos
* data/hora
* origem da requisição
* IP
* user agent

---

## 25. Regras para o Agent de IA

Ao construir a aplicação, o Agent de IA deve obedecer às seguintes regras:

1. Não colocar regra de negócio dentro de Resources, Pages, Widgets ou Actions do Filament.
2. Não colocar regra de negócio diretamente em Models Eloquent.
3. Não usar Facades do Laravel dentro do domínio.
4. Não criar dependência do domínio com Laravel, Filament, Eloquent, Redis, Storage ou Queue.
5. Criar contratos no domínio quando precisar de persistência ou serviços externos.
6. Implementar contratos na camada Infrastructure.
7. Manter a organização por contexto e sub-contexto.
8. Usar tenant_id em todos os dados operacionais sensíveis do ERP.
9. Respeitar empresa_id e filial_id quando o dado depender da estrutura operacional.
10. Garantir que o Painel Admin e o Painel Cliente tenham permissões separadas.
11. Garantir que cada tenant tenha exatamente um master ativo.
12. Garantir auditoria para ações críticas.
13. Preparar o sistema para Laravel Octane, evitando estado compartilhado indevido.
14. Usar Redis para cache, filas, locks e sessões conforme necessário.
15. Usar filas para processos demorados ou integrações externas.
16. Não implementar storage remoto nesta fase.
17. Criar abstração de storage mesmo usando disco local.
18. Escrever código testável e organizado por camada.
19. Evitar acoplamento entre contextos.
20. Não criar microserviços nesta fase.

---

## 26. Resumo Final

O ERP será um SaaS multi-tenant construído com Laravel Octane, Filament v5 e PostgreSQL.

A aplicação terá dois painéis Filament:

1. Painel Admin da Plataforma

   * Path: /admin
   * Sem tenant
   * Usado pela equipe interna
   * Possui perfis próprios da plataforma

2. Painel Cliente / ERP

   * Path: /app/{tenant:slug}
   * Tenant-aware usando Tenancy do Filament
   * Usado pelos usuários dos tenants
   * Permite operação do ERP

O nome interno da entidade principal será Tenant.

Um Tenant poderá possuir várias Empresas.

Uma Empresa poderá possuir uma Matriz e várias Filiais.

Cada Tenant deverá possuir exatamente um usuário master ativo.

O master poderá ser transferido para outro usuário do mesmo Tenant.

O próprio Tenant poderá criar seus perfis de acesso.

Os perfis do Tenant serão separados dos perfis da Plataforma.

Usuários do Tenant não terão permissões administrativas da Plataforma.

Usuários da Plataforma não usarão perfis criados dentro do Tenant.

O isolamento principal dos dados será feito por tenant_id.

Dados operacionais também poderão possuir empresa_id e filial_id quando necessário.

O sistema deverá garantir isolamento por Tenancy do Filament, middleware, policies, repositories tenant-aware, constraints no banco, auditoria e testes automatizados.

A arquitetura será guiada pelo negócio, não pelo framework.

Laravel, Filament, Eloquent, PostgreSQL, Redis, filas e storage serão tratados como infraestrutura ou apresentação.

O domínio deve permanecer limpo, independente e protegido de detalhes técnicos.
