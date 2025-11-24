# NATS Subjects Documentation

Este documento descreve todos os subjects NATS utilizados no MCP-HULK para comunicação entre serviços.

## Visão Geral

O MCP-HULK utiliza NATS JetStream para comunicação assíncrona entre componentes. Os subjects seguem o padrão hierárquico do NATS.

## Convenções de Nomenclatura

- **Formato:** `mcp-profile-unified.<componente>.<ação>.<recurso>`
- **Exemplo:** `mcp-profile-unified.state.update.mcp`
- **Wildcards:** `*` para qualquer palavra, `>` para qualquer sufixo

## Subjects por Componente

### State Management (B3)

#### Estado de MCPs
- `mcp-profile-unified.state.mcp.create` - Criação de novo MCP
- `mcp-profile-unified.state.mcp.update` - Atualização de MCP existente
- `mcp-profile-unified.state.mcp.delete` - Exclusão de MCP
- `mcp-profile-unified.state.mcp.snapshot` - Criação de snapshot de estado

#### Eventos de Estado
- `mcp-profile-unified.state.events.>` - Todos os eventos de estado
- `mcp-profile-unified.state.events.mcp` - Eventos relacionados a MCPs
- `mcp-profile-unified.state.events.template` - Eventos relacionados a templates
- `mcp-profile-unified.state.events.deployment` - Eventos relacionados a deployments

#### Cache
- `mcp-profile-unified.state.cache.invalidate` - Invalidação de cache
- `mcp-profile-unified.state.cache.update` - Atualização de cache

### MCP Protocol (B2)

#### Operações MCP
- `mcp-profile-unified.mcp.generate` - Geração de projeto MCP
- `mcp-profile-unified.mcp.validate` - Validação de projeto MCP
- `mcp-profile-unified.mcp.deploy` - Deploy de projeto MCP
- `mcp-profile-unified.mcp.status` - Status de operações MCP

#### Handlers
- `mcp-profile-unified.mcp.handlers.>` - Todos os handlers MCP
- `mcp-profile-unified.mcp.handlers.tools` - Handlers de tools
- `mcp-profile-unified.mcp.handlers.resources` - Handlers de resources

### AI Layer (B6)

#### Operações de IA
- `mcp-profile-unified.ai.chat` - Requisições de chat
- `mcp-profile-unified.ai.rag` - Operações de RAG
- `mcp-profile-unified.ai.memory` - Operações de memória
- `mcp-profile-unified.ai.finetune` - Operações de fine-tuning

#### Modelos
- `mcp-profile-unified.ai.models.>` - Operações com modelos
- `mcp-profile-unified.ai.models.load` - Carregamento de modelo
- `mcp-profile-unified.ai.models.unload` - Descarregamento de modelo

### Infrastructure (B7)

#### Mensageria
- `mcp-profile-unified.infrastructure.messaging.>` - Mensagens de infraestrutura
- `mcp-profile-unified.infrastructure.storage.>` - Operações de storage
- `mcp-profile-unified.infrastructure.compute.>` - Operações de compute

### Services Layer (B15)

#### Orquestração
- `mcp-profile-unified.services.orchestration.>` - Operações de orquestração
- `mcp-profile-unified.services.workflows.>` - Workflows de serviços

### Monitoring (B14)

#### Métricas
- `mcp-profile-unified.monitoring.metrics.>` - Publicação de métricas
- `mcp-profile-unified.monitoring.alerts` - Alertas do sistema

#### Health Checks
- `mcp-profile-unified.monitoring.health.>` - Health checks de componentes

## Padrões de Uso

### Request/Response
Para operações síncronas, use o padrão request/reply do NATS:
- **Request:** `mcp-profile-unified.<componente>.<ação>`
- **Reply:** `_INBOX.<unique-id>`

### Pub/Sub
Para eventos assíncronos:
- **Publisher:** Publica em `mcp-profile-unified.<componente>.<evento>`
- **Subscriber:** Subscreve em `mcp-profile-unified.<componente>.<evento>` ou `mcp-profile-unified.<componente>.>` para múltiplos eventos

### JetStream
Para garantia de entrega e persistência:
- **Stream:** `MCP_HULK_STREAM`
- **Consumer:** `mcp-profile-unified-consumer-<componente>`

## Exemplos de Uso

### Publicar Evento de Criação de MCP
```go
nc.Publish("mcp-profile-unified.state.mcp.create", data)
```

### Subscrever a Todos os Eventos de Estado
```go
nc.Subscribe("mcp-profile-unified.state.events.>", handler)
```

### Request/Response para Validação
```go
msg, err := nc.Request("mcp-profile-unified.mcp.validate", data, timeout)
```

## Segurança

- Todos os subjects são prefixados com `mcp-profile-unified.` para evitar conflitos
- Use autenticação NATS para proteger os subjects
- Considere usar JetStream para operações críticas que requerem garantia de entrega

## Manutenção

Este documento deve ser atualizado sempre que novos subjects forem adicionados ao sistema.

**Última atualização:** 2025-11-18

