The Triggerware JavaScript SDK is a typed client for calling a Triggerware server from JavaScript or TypeScript. It exposes Triggerware resources such as tables, queries, triggers, agents, tools, and connectors through focused service objects. Use it to avoid building JSON-RPC requests and translating Triggerware's wire-format fields yourself. It also provides convenient cursor, saved-query, and trigger-watching interfaces for working with returned data.

By default, a locally running Triggerware server accepts TCP SDK connections at `localhost:5221`.

1. `new TriggerwareClient(peer: Peer): TriggerwareClient`

   For creating a Triggerware client around an existing JSON-RPC peer.

2. `TriggerwareClient.connectTcp(address: string): Promise<TriggerwareClient>`

   For connecting directly to a Triggerware server at a TCP address. Use `localhost:5221` for the default local server.

3. `TriggerwareClient.connectWs(url: string, apiKey: string): Promise<TriggerwareClient>`

   For connecting to Triggerware over WebSocket and authorizing the connection with an API key.

4. `TriggerwareClient.close(): Promise<void>`

   For closing the client's JSON-RPC connection.

5. `TriggerwareClient.waitClosed(): Promise<void>`

   For waiting until the client's JSON-RPC connection has closed.

6. `TriggerwareClient[Symbol.asyncDispose](): Promise<void>`

   For closing the client when it is disposed through JavaScript's asynchronous disposal protocol.

7. `new ConfigurationService(peer: Peer): ConfigurationService`

   For creating a service that manages Triggerware's instance configuration.

8. `ConfigurationService.get(): Promise<Configuration>`

   For retrieving the current Triggerware configuration without its API key.

9. `ConfigurationService.set(config: ConfigurationUpdate): Promise<Configuration | { url: string }>`

   For updating configuration fields or starting the secure browser-based configuration flow.

10. `ConfigurationService.refresh(): Promise<Configuration>`

    For reloading Triggerware's configuration from disk.

11. `new TablesService(peer: Peer): TablesService`

    For creating a service that manages Triggerware tables.

12. `TablesService.create(creation: TableCreation): Promise<Table>`

    For creating a table from an explicit definition or a natural-language prompt.

13. `TablesService.get(name: string | string[]): Promise<Table | Table[]>`

    For retrieving one or more table definitions.

14. `TablesService.update(name: string, update: TableUpdate): Promise<Table>`

    For updating a standalone table's definition.

15. `TablesService.list(): Promise<string[]>`

    For listing the names of all registered tables.

16. `TablesService.delete(name: string | string[]): Promise<void>`

    For deleting one or more standalone tables.

17. `TablesService.sync(options?: TablesSyncOptions): Promise<void>`

    For reconciling table definitions on disk with the tables registered in Triggerware.

18. `TablesService.configure(name: string, options?: { config?: JsonObject; secure?: boolean }): Promise<AuthorizationResult>`

    For configuring a standalone table directly or through Triggerware's secure configuration flow.

19. `tableMetadataFromString(contents: string): TableMetadata`

    For parsing YAML table metadata into the SDK's camel-cased `TableMetadata` shape.

27. `new ConnectorsService(peer: Peer): ConnectorsService`

    For creating a service that manages installed Triggerware connectors.

28. `ConnectorsService.install(install: ConnectorInstall): Promise<AuthorizationResult>`

    For installing a catalog or Git-based connector and returning any authorization URL it requires.

29. `ConnectorsService.get(name: string | string[], options?: { tag?: string }): Promise<Connector | Connector[]>`

    For retrieving the configuration and registered resources of one or more installed connectors.

30. `ConnectorsService.list(): Promise<string[]>`

    For listing installed connectors.

31. `ConnectorsService.configure(name: string, options?: { config?: JsonObject; tag?: string; secure?: boolean }): Promise<AuthorizationResult>`

    For configuring an installed connector directly or through the secure configuration flow.

32. `ConnectorsService.authorize(name: string, options?: { tag?: string }): Promise<string>`

    For starting a connector's OAuth authorization flow and retrieving its authorization URL.

33. `ConnectorsService.catalog(): Promise<ConnectorCatalogEntry[]>`

    For retrieving the connectors available in Triggerware's catalog.

34. `ConnectorsService.describe(reference: ConnectorReference): Promise<ConnectorDescription>`

    For inspecting a catalog or Git-based connector before installation.

35. `ConnectorsService.uninstall(name: string | string[], options?: { tag?: string }): Promise<void>`

    For uninstalling one or more connectors and their registered resources.

36. `new AgentsService(peer: Peer): AgentsService`

    For creating a service that manages and runs Triggerware agents.

37. `AgentsService.create(creation: AgentCreation): Promise<Agent>`

    For creating an agent from an explicit definition or a natural-language prompt.

38. `AgentsService.get(name: string | string[]): Promise<Agent | Agent[]>`

    For retrieving one or more agent definitions.

39. `AgentsService.update(name: string, update: AgentUpdate): Promise<Agent>`

    For updating an existing agent's prompt, metadata, or instructions.

40. `AgentsService.list(): Promise<string[]>`

    For listing all agent names.

41. `AgentsService.delete(name: string | string[]): Promise<void>`

    For deleting one or more agents.

42. `AgentsService.run(name: string, data: JsonObject): Promise<JsonObject>`

    For running an agent manually with a JSON object as its input.

43. `AgentsService.sync(options?: { agents?: string[]; connectors?: string[] }): Promise<void>`

    For reconciling agent definitions on disk with agents registered in Triggerware.

44. `new ToolsService(peer: Peer): ToolsService`

    For creating a service that manages Triggerware agent tools.

45. `ToolsService.create(creation: ToolCreation): Promise<Tool>`

    For creating a standalone tool from an explicit definition or a natural-language prompt.

46. `ToolsService.get(name: string | string[]): Promise<Tool | Tool[]>`

    For retrieving one or more tool definitions.

47. `ToolsService.update(name: string, update: ToolUpdate): Promise<Tool>`

    For updating a standalone tool's definition.

48. `ToolsService.list(): Promise<string[]>`

    For listing all registered tool names.

49. `ToolsService.delete(name: string | string[]): Promise<void>`

    For deleting one or more standalone tools.

50. `ToolsService.sync(options?: ToolsSyncOptions): Promise<void>`

    For reconciling tool definitions on disk with tools registered in Triggerware.

51. `ToolsService.configure(name: string, options?: { config?: JsonObject; secure?: boolean }): Promise<AuthorizationResult>`

    For configuring a standalone tool directly or through Triggerware's secure configuration flow.

52. `toolMetadataFromString(contents: string): ToolMetadata`

    For parsing YAML tool metadata into the SDK's camel-cased `ToolMetadata` shape.

53. `new LoggingService(peer: Peer): LoggingService`

    For creating a service that controls Triggerware's runtime log level.

54. `LoggingService.set(level: LogLevel): Promise<void>`

    For setting the minimum level written to Triggerware's operational log.

55. `new McpService(peer: Peer): McpService`

    For creating a service that forwards MCP operations through Triggerware.

56. `McpService.call<T = unknown>(method: string, params?: JsonObject): Promise<T>`

    For calling a method on Triggerware's built-in MCP endpoint.

57. `new QueriesService(peer: Peer): QueriesService`

    For creating a service that manages saved Triggerware queries.

58. `QueriesService.create(creation: QueryCreation): Promise<Query>`

    For creating a saved query from SQL or a natural-language prompt.

59. `QueriesService.convert(conversion: QueryConversion): Promise<QueryFetch>`

    For converting a saved query into a trigger and returning its initial baseline rows.

60. `QueriesService.get(name: string | string[]): Promise<Query | Query[]>`

    For retrieving one or more saved queries as stateful query objects.

61. `QueriesService.list(): Promise<string[]>`

    For listing all saved query names.

62. `QueriesService.delete(name: string | string[]): Promise<void>`

    For deleting one or more saved queries.

63. `new Query(peer: Peer, definition: QueryDefinition): Query`

    For representing a saved query and its local iteration state.

64. `Query.reset(): Promise<void>`

    For resetting the saved query's server-side cursor and refreshing its definition.

65. `Query.fetch(options?: QueryFetchOptions): Promise<Row[]>`

    For fetching the next batch of rows from a saved query.

66. `Query.next(options?: QueryFetchOptions): Promise<Row | null>`

    For retrieving the next individual saved-query row or returning `null` when exhausted.

67. `Query[Symbol.asyncIterator](): AsyncIterator<Row>`

    For iterating asynchronously over rows from the saved query.

68. `new RuntimesService(peer: Peer): RuntimesService`

    For creating a service that manages Triggerware's external runtimes.

69. `RuntimesService.list(): Promise<string[]>`

    For listing installed external runtimes.

70. `RuntimesService.install(name: ExternalRuntime): Promise<void>`

    For installing the selected Python or Node runtime.

71. `RuntimesService.uninstall(name: ExternalRuntime): Promise<void>`

    For uninstalling the selected external runtime.

72. `new SystemService(peer: Peer): SystemService`

    For creating a service that accesses Triggerware system and connection operations.

73. `SystemService.health(): Promise<Health>`

    For checking whether the Triggerware server is healthy enough to accept requests.

74. `SystemService.update(): Promise<SystemUpdate>`

    For updating the local Triggerware installation and reporting the updated components and restart requirement.

75. `SystemService.authorize(apiKey: string): Promise<boolean>`

    For authorizing a WebSocket connection with a Triggerware API key.

76. `SystemService.authorized(): Promise<boolean>`

    For checking whether the current connection is authorized.

77. `new TriggersService(peer: Peer): TriggersService`

    For creating a service that manages and watches Triggerware triggers.

78. `TriggersService.create(creation: TriggerCreation): Promise<Trigger>`

    For creating a trigger from an explicit query definition or a natural-language prompt.

79. `TriggersService.get(name: string | string[]): Promise<Trigger | Trigger[]>`

    For retrieving one or more trigger definitions.

80. `TriggersService.update(name: string, update: TriggerUpdate): Promise<Trigger>`

    For updating an existing trigger's query, schedule, execution settings, or enabled state.

81. `TriggersService.list(): Promise<string[]>`

    For listing all registered trigger names.

82. `TriggersService.delete(name: string | string[]): Promise<void>`

    For deleting one or more triggers.

83. `TriggersService.enable(name: string): Promise<void>`

    For enabling scheduled execution of a trigger.

84. `TriggersService.disable(name: string): Promise<void>`

    For disabling scheduled execution of a trigger.

85. `TriggersService.run(name: string, options?: RunOptions): Promise<TriggerDelta>`

    For running a trigger immediately and returning its added and deleted rows.

86. `TriggersService.poll(name: string): Promise<TriggerDelta[]>`

    For draining and returning the trigger's cached deltas.

87. `TriggersService.watch(name: string, callback: TriggerCallback, options?: { resumeWindowMs?: number }): Promise<string>`

    For subscribing to a trigger's retained and future deltas and receiving a resume token.

88. `TriggersService.resume(name: string, resumeToken: string, callback: TriggerCallback, options?: { resumeWindowMs?: number }): Promise<string>`

    For resuming a trigger subscription from a valid token and receiving the active token.

89. `TriggersService.unwatch(options: { name?: string; resumeToken?: string }): Promise<void>`

    For stopping a trigger subscription by trigger name or resume token.
