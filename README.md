# Jujuba para Windows

[![Baixar o Jujuba para Windows 64 bits](assets/baixar-windows.svg)](https://github.com/valentelucass/jujuba-realeases/releases/latest)

O Jujuba reúne um explorador de bancos de dados, o monitor de processos do PM2 e fluxogramas com IA. O explorador aceita SQL Server, MySQL, PostgreSQL, SQLite, MongoDB e Redis.

### Monitor de banco em ação

![Demonstração animada do monitor de banco do Jujuba](assets/monitor-do-banco.gif)

## Instalar ou atualizar

1. Abra a [versão mais recente](https://github.com/valentelucass/jujuba-realeases/releases/latest) e, em **Assets**, baixe o arquivo `Jujuba_*_x64-setup.exe`.
2. Execute o instalador e abra o Jujuba pelo menu Iniciar.
3. A partir da versão **0.1.91**, abra **Atualizações** no rodapé do Jujuba para consultar e instalar novas versões. Para migrar de uma versão anterior, execute o instalador mais recente sobre a instalação existente.

O instalador, a assinatura usada pelo atualizador e o manifesto de cada versão estão no [histórico de releases](https://github.com/valentelucass/jujuba-realeases/releases).

## Referências

- Visualização do consumo de recursos por processo no Windows. [System Informer](https://github.com/winsiderss/systeminformer)
- Ícones dos bancos de dados de [Devicon](https://github.com/devicons/devicon/tree/v2.17.0), com [licença do Devicon](https://github.com/devicons/devicon/blob/v2.17.0/LICENSE).

- [ByteTable, commit a56ee2d](https://github.com/Rezwanul-Haque/byteTable/tree/a56ee2db01389ae24fbb8b64a3ffddb13375ec45) para arquitetura, catálogo e grade.
- [VeloxDB, commit ed58ff7](https://github.com/veloxbase/veloxdb/tree/ed58ff79acba554dd56444e54f6cdca64dede246) para árvore e diagrama.
- [Tabularis SQL Server Plugin, commit 5e03e8d](https://github.com/TabularisDB/tabularis-sqlserver-plugin/blob/5e03e8dec3fe29169e716b78d8c63a0b5091a2c5/src/driver/pool.rs) para autenticação integrada e verificação TLS.
- [OpenMetadata](https://github.com/open-metadata/OpenMetadata) para catálogo e dependências. [HyperDX](https://github.com/hyperdxio/hyperdx) para controles de filtros e resultados. [Trigger.dev](https://github.com/triggerdotdev/trigger.dev) como referência para histórico de ETL.
- [Apache ECharts](https://github.com/apache/echarts-examples) para os gráficos de armazenamento e desempenho. [Grafana para SQL Server](https://github.com/grafana/grafana-mssql-datasource) como referência para séries temporais e filtros por período.
